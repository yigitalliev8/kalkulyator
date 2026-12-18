Kalkulator

Калькулятор на Flowgorithm · Flowgorithm'da kalkulyator

Языки / Tillar: Русский · O‘zbekcha

<!-- Добавьте скриншот блок-схемы / Blok-sxema skrinshotini qo‘shing: ![Blok-sxema](kalkulator.png) -->
Русский

Интерактивный консольный калькулятор, построенный в виде блок-схемы в Flowgorithm. Программа запрашивает два числа и арифметическую операцию, выводит результат и повторяет вычисления, пока пользователь сам не решит выйти.

Интерфейс программы (подсказки и сообщения) — на узбекском языке.

Учебный проект: ввод и вывод данных, ветвление if / else, вложенные циклы while, проверка пользовательского ввода.

Возможности
Четыре операции: сложение +, вычитание -, умножение *, деление /
Проверка операции: при вводе любого другого символа программа просит ввести её заново
Защита от деления на ноль: если выбрано / и второе число равно 0, программа просит ввести другое число
Любое количество вычислений подряд, без перезапуска программы
Результат хранится как вещественное число, поэтому деление даёт дробный ответ (7 / 2 = 3.5)
Как это работает
Переменной tugash присваивается значение "yoq", и запускается главный цикл.
Пользователь вводит первое число (a).
Пользователь вводит операцию (amal). Пока это не +, -, * или /, запрос повторяется.
Пользователь вводит второе число (b). Если операция / и b = 0, запрос повторяется, пока не будет введено число, отличное от нуля.
Результат вычисляется в зависимости от операции и выводится на экран.
Программа спрашивает, завершать ли работу. Ответ yoq запускает новое вычисление, любой другой ответ (например, ha) завершает программу.
Переменные
Переменная	Тип	Назначение
a, b	Integer	Первое и второе число
c	Real	Результат вычисления
amal	String	Знак операции (+, -, *, /)
tugash	String	Признак выхода: "yoq" — продолжать работу
Сообщения программы
Узбекский текст	Значение
1-son / 2-son	Первое / второе число
amal	Операция
Amal noto'g'ri qayta kiriting:	Неверная операция, введите ещё раз
Sonni 0 ga bo'lish mumkin emas. Boshqa 0 bo'lmagan son yozing!	На ноль делить нельзя, введите другое число
Javob:	Ответ
Dastur to‘xtatilsinmi? (ha/yoq)	Завершить программу? (да / нет)
Kalkulyator ishini tugatdi !	Калькулятор завершил работу
Запуск
Скачайте и установите Flowgorithm (бесплатная программа для создания и запуска блок-схем).
Скачайте файл kalkulator.fprg из этого репозитория.
Откройте его в Flowgorithm (File → Open) и нажмите Run.
Вводите данные в окне консоли.

Из Flowgorithm блок-схему можно также преобразовать в исходный код на других языках программирования.

Пример работы
1-son
7
amal
/
2-son
0
Sonni 0 ga bo'lish mumkin emas. Boshqa 0 bo'lmagan son yozing!
2
3.5
Javob: 3.5
Dastur to‘xtatilsinmi? (ha/yoq)
ha
Kalkulyator ishini tugatdi !
Ограничения
Числа a и b имеют тип Integer, поэтому принимаются только целые числа. Дробные значения вызовут ошибку ввода.
Поддерживаются только четыре базовые операции.
На вопрос о завершении любой ответ, кроме yoq, закрывает программу.
Идеи для развития
Заменить тип a и b на Real, чтобы работать с дробными числами
Добавить операции: остаток от деления, возведение в степень, квадратный корень
Сохранять историю вычислений
Перевести интерфейс на русский и английский языки
Структура проекта
├── kalkulator.fprg   # блок-схема калькулятора (Flowgorithm 4.2)
└── README.md         # описание проекта
O‘zbekcha

Flowgorithm dasturida blok-sxema ko‘rinishida yaratilgan interaktiv konsol kalkulyatori. Dastur ikkita son va arifmetik amalni so‘raydi, natijani chiqaradi va foydalanuvchi o‘zi chiqishni tanlamaguncha hisob-kitobni takrorlayveradi.

Dastur interfeysi (so‘rovlar va xabarlar) o‘zbek tilida.

O‘quv loyihasi: ma’lumotlarni kiritish va chiqarish, if / else tarmoqlanishi, ichma-ich while sikllari, foydalanuvchi kiritgan ma’lumotlarni tekshirish.

Imkoniyatlar
To‘rtta amal: qo‘shish +, ayirish -, ko‘paytirish *, bo‘lish /
Amalni tekshirish: boshqa belgi kiritilsa, dastur uni qayta kiritishni so‘raydi
Nolga bo‘lishdan himoya: / tanlangan va ikkinchi son 0 bo‘lsa, dastur boshqa son kiritishni so‘raydi
Dasturni qayta ishga tushirmasdan istalgancha ketma-ket hisoblash
Natija haqiqiy (Real) son sifatida saqlanadi, shuning uchun bo‘lish kasr javob beradi (7 / 2 = 3.5)
Qanday ishlaydi
tugash o‘zgaruvchisiga "yoq" qiymati beriladi va asosiy sikl boshlanadi.
Foydalanuvchi birinchi sonni (a) kiritadi.
Foydalanuvchi amalni (amal) kiritadi. U +, -, * yoki / bo‘lmaguncha, so‘rov takrorlanadi.
Foydalanuvchi ikkinchi sonni (b) kiritadi. Amal / va b = 0 bo‘lsa, noldan farqli son kiritilmaguncha so‘rov takrorlanadi.
Amalga qarab natija hisoblanadi va ekranga chiqariladi.
Dastur ishni tugatish kerakmi, deb so‘raydi. yoq javobi yangi hisob-kitobni boshlaydi, boshqa har qanday javob (masalan, ha) dasturni tugatadi.
O‘zgaruvchilar
O‘zgaruvchi	Turi	Vazifasi
a, b	Integer	Birinchi va ikkinchi son
c	Real	Hisoblash natijasi
amal	String	Amal belgisi (+, -, *, /)
tugash	String	Chiqish belgisi: "yoq" — ishni davom ettirish
Ishga tushirish
Flowgorithm dasturini yuklab oling va o‘rnating (blok-sxemalarni yaratish va ishga tushirish uchun bepul dastur).
Ushbu repozitoriydan kalkulator.fprg faylini yuklab oling.
Uni Flowgorithm'da oching (File → Open) va Run tugmasini bosing.
Ma’lumotlarni konsol oynasida kiriting.

Flowgorithm'dan blok-sxemani boshqa dasturlash tillaridagi manba kodiga ham aylantirish mumkin.

Ishlash namunasi
1-son
7
amal
/
2-son
0
Sonni 0 ga bo'lish mumkin emas. Boshqa 0 bo'lmagan son yozing!
2
3.5
Javob: 3.5
Dastur to‘xtatilsinmi? (ha/yoq)
ha
Kalkulyator ishini tugatdi !
Cheklovlar
a va b sonlari Integer turida, shuning uchun faqat butun sonlar qabul qilinadi. Kasr son kiritilsa, kiritish xatosi yuz beradi.
Faqat to‘rtta asosiy amal qo‘llab-quvvatlanadi.
Dasturni tugatish haqidagi savolga yoqdan boshqa har qanday javob dasturni yopadi.
Rivojlantirish g‘oyalari
Kasr sonlar bilan ishlash uchun a va b turini Real ga almashtirish
Yangi amallar qo‘shish: bo‘lishdan qoldiq, darajaga ko‘tarish, kvadrat ildiz
Hisob-kitoblar tarixini saqlash
Interfeysni rus va ingliz tillariga tarjima qilish
Loyiha tuzilishi
├── kalkulator.fprg   # kalkulyator blok-sxemasi (Flowgorithm 4.2)
└── README.md         # loyiha tavsifi
