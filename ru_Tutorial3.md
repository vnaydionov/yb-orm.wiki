## Выборка объектов (tut3.cpp)

Воспользуемся схемой данных из [Tutorial2](ru_Tutorial2): «Отображение
связи таблиц один-ко-многим». Имеются две таблицы: Клиенты (`client_tbl`) и
Заказы (`order_tbl`), у одного клиента может быть ноль или более заказов.
Определим отображение таблиц в классы и отношения классов в виде XML файла:

    
    
    <schema>
        <table name="client_tbl" sequence="client_seq" class="Client" xml-name="client">
            <column name="id" type="longint">
                <primary-key />
            </column>
            <column name="dt" type="datetime" null="false" default="sysdate" />
            <column name="name" type="string" size="100" null="false" />
            <column name="email" type="string" size="100" null="false" />
            <column name="phone" type="string" size="50" null="true" />
            <column name="budget" type="decimal" />
        </table>
        <table name="order_tbl" sequence="order_seq" class="Order" xml-name="order">
            <column name="id" type="longint">
                <primary-key />
            </column>
            <column name="client_id" type="longint" null="false">
                <foreign-key table="client_tbl" key="id"/>
            </column>
            <column name="dt" type="datetime" null="false" default="sysdate" />
            <column name="memo" type="string" size="100" />
            <column name="total_sum" type="decimal" null="false" />
            <column name="paid_sum" type="decimal" default="0" />
            <column name="paid_dt" type="datetime" />
        </table>
        <relation type="one-to-many">
            <one class="Client" property="orders" />
            <many class="Order" property="owner" />
        </relation>
    </schema>

Если необходимо, генерируем SQL код для создания таблиц и прочих элементов
схемы данных. Указываем при генерации целевой диалект SQL, на текущий момент
один из `SQLITE`, `MYSQL`, `POSTGRES`, `ORACLE`, `INTERBASE`. Полученный
скрипт можно накатить стандартным клиентом для соответствующей БД, например
`sqlplus` для Oracle.

    
    
    $(YBORM_ROOT)/bin/yborm_gen --ddl tutorial/tut3.xml MYSQL script.sql

Генерируем доменные классы с помощью той же утилиты, но с другим ключом. Если
классы уже были созданы, но со временем состав полей в таблицах поменялся, то
можно использовать утилиту для обновления состава атрибутов в доменных
классах.

    
    
    $(YBORM_ROOT)/bin/yborm_gen --domain tutorial/tut3.xml domain/

Для работы с базой данных нам понадобится объект `Engine`, который берет на
себя все операции с уровнем SQL. Объекту `Engine` для работы необходимо
предоставить

1. либо отдельный объект-подключение к базе `SqlConnection`, через который будут выполняться SQL операторы; 

2. либо пул подключений `SqlPool`, который сам может управлять соединениями, выдавая из пула соединение по требованию или создавая новое. 

В примере ниже объект `Engine` использует одно явно заданное подключение.
Поверх `Engine` работает объект `Session`, он отслеживает состояние всех
объектов, выполняет загрузку и сохранение объектов, когда требуется.

    
    
        auto_ptr<SqlConnection> conn(
            new SqlConnection("mysql+odbc://test1_usr:test1_pwd@test1_dsn"));
        Engine engine(Engine::READ_WRITE, conn);
        Session session(init_schema(), &engine);

Для краткости, в один из конструкторов `Session`, можно также передать строку
параметров для подключения.

    
    
        Session session(init_schema(), "mysql+odbc://test1_usr:test1_pwd@test1_dsn");

Рассмотрим несколько примеров запросов. **Простейший случай: выбрать объект по
его первичному ключу**. Для этого можно просто сконструировать доменный объект
с параметром-первичным ключом. Этот доменный объект автоматически подгрузит
все свои атрибуты при первом обращении к ним. До этого момента он пребывает в
так называемом «призрачном» состоянии. Этот приём называется «ленивой
загрузкой». Может и так оказаться, что объект с указанным значением первичного
ключа не существует в базе, в этом случае при обращении к атрибуту будет
брошено исключение.

    
    
        Client client(session, 32738);
        try {
          cout << client.name.value() << endl;
        } catch (NoDataFound &) {
          cerr << "No such client\n";
        }
    SQL:
    SELECT client_tbl.id, client_tbl.dt, client_tbl.name, client_tbl.email, client_tbl.budget FROM client_tbl WHERE client_tbl.id = ?

Часто требуется выбрать объект по произвольному условию, которое не
обязательно может быть фильтром по первичному ключу. Вот **как можно запросить
один объект Клиент, отфильтровав по имени.**

    
    
        Client client = query<Client>(session)
          .filter_by(Client::c.name == name).one();
    SQL:
    SELECT client_tbl.id, client_tbl.dt, client_tbl.name, client_tbl.email, client_tbl.budget FROM client_tbl WHERE client_tbl.name = ?

Шаблонная функция `query<R>()` возвращает объект-запрос `QueryObj`, к которому
можно добавлять условия фильтрации и сортировки. В качестве параметра `R`
можно указать доменный класс. Для выборки одного объекта используйте метод
`one()` класса `QueryObj`. Если объект не будет найден или объектов будет
больше чем один, в обоих случаях будет брошено исключение `NoDataFound`. Для
выборки всех объектов по какому-либо критерию используйте метод `all()` класса
`QueryObj`, возвращающий коллекцию, по которой можно пройти в цикле, используя
итераторы. Итератор является «ленивым», он достаёт очередную запись из курсора
при обращении к ней. **Пример: выбрать все неоплаченные заказы, у которых
сумма больше определённой.**

    
    
        DomainResultSet<Order> rs = query<Order>(session)
          .filter_by(Order::c.total_sum > Decimal(100)
               && Order::c.paid_dt == YB_NULL).all();
        BOOST_FOREACH(Order order, rs) {
          cout << order.id.value() << ",";
        }
    SQL:
    SELECT order_tbl.id, order_tbl.client_id, order_tbl.dt, order_tbl.memo, 
     order_tbl.total_sum, order_tbl.paid_sum, order_tbl.paid_dt 
    FROM order_tbl WHERE (order_tbl.total_sum > ?) AND (order_tbl.paid_dt IS NULL)

Для объекта `QueryObj` можно применять и метод `count()`. Этот вызов
преобразует запрос в подзапрос, по которому подсчитывается количество
элементов. Данный метод возвращает целое число. **Пример: посчитать количество
заказов заданного клиента.**

    
    
        cout << "Order count: " << query<Order>(session)
          .filter_by(Order::c.client_id == 32738).count() << endl;
    SQL:
    SELECT COUNT(*) CNT FROM (
    SELECT order_tbl.id, order_tbl.client_id, order_tbl.dt, order_tbl.memo, order_tbl.total_sum,
     order_tbl.paid_sum, order_tbl.paid_dt 
    FROM order_tbl WHERE order_tbl.client_id = ?) X

Часто бывает необходимо реализовать механизм прокрутки страниц, для этого
нужно получить не весь результат запроса, в только строки для показа на
определенной странице. У объекта `QueryObj` можно вызвать метод `range()`.
Этот метод модифицирует запрос с учетом специфики текущего диалекта SQL.
Первый параметр указывает начальную позицию диапазона (элементы нумеруются с
0), второй элемент — конечную позицию (не включается). **Пример: пейджер по
пользовательским заказам, вывести элементы с 30 по 39.**

    
    
        DomainResultSet<Order> rs = query<Order>(session)
          .filter_by(Order::c.client_id == 32738)
          .order_by(Order::c.dt)
          .range(30, 40).all();
        BOOST_FOREACH(Order order, rs) {
          cout << order.id << ",";
        }
    SQL:
    SELECT order_tbl.id, order_tbl.client_id, order_tbl.dt, order_tbl.memo, 
     order_tbl.total_sum, order_tbl.paid_sum, order_tbl.paid_dt 
    FROM order_tbl WHERE (order_tbl.client_id = ?)
    ORDER BY order_tbl.dt
    LIMIT ? OFFSET ?
    params: (32738, 10, 30)
    

Иногда бывают нужны более сложные запросы, включающие связки таблиц по
внешнему ключу. В YB.ORM параметром шаблонной функции `query<R>()` может быть
не только доменный объект, но и кортеж (`boost::tuple`) из нескольких доменных
классов, порядок важен. В этом случае между каждой парой соседних классов из
указанного списка должно существовать явное отношение, чтобы можно было
вычислить условие связки таблиц. **Предположим, нужно извлечь все заказы, с
фильтром по сумме, вместе с их соответствующими клиентами. Результат
отсортировать по ID клиента, затем заказа.**

    
    
        typedef tuple<Order, Client> Pair; 
        DomainResultSet<Pair> rs = query<Pair>(session) 
          .filter_by(Order::c.total_sum > Decimal("3.14") 
               && Client::c.budget != YB_NULL)
          .order_by(ExpressionList(Client::c.id, Order::c.id)).all(); 
        BOOST_FOREACH(Pair pair, rs) { 
          cout << pair.get<1>().name.value() 
            << " " << pair.get<0>().total_sum.value() << endl; 
        } 
    SQL:
    SELECT order_tbl.id, order_tbl.client_id, order_tbl.dt, order_tbl.memo, order_tbl.total_sum,
     order_tbl.paid_sum, order_tbl.paid_dt, 
     client_tbl.id, client_tbl.dt, client_tbl.name, client_tbl.email, client_tbl.budget 
    FROM order_tbl JOIN client_tbl ON (client_tbl.ID = order_tbl.client_id) 
    WHERE (order_tbl.total_sum > ?) AND (client_tbl.budget IS NOT NULL) 
    ORDER BY client_tbl.id, order_tbl.id 

В данном случае ленивая коллекция `rs` будет возвращать пары объектов Заказ,
Клиент.

