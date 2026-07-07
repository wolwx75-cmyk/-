<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Юлия Лутидзе | Фотограф</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background: #faf9f7;
            color: #1e1e1e;
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header {
            padding: 30px 0 20px;
            border-bottom: 1px solid #e8e5e0;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .logo {
            font-size: 26px;
            font-weight: 300;
            letter-spacing: 4px;
            text-transform: uppercase;
        }

        .logo span {
            font-weight: 600;
            color: #b08a7a;
        }

        nav a {
            margin-left: 30px;
            text-decoration: none;
            color: #1e1e1e;
            font-size: 15px;
            letter-spacing: 1px;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #b08a7a;
        }

        .hero {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            padding: 60px 0;
            gap: 40px;
        }

        .hero-text {
            flex: 1 1 300px;
        }

        .hero-text h1 {
            font-size: 48px;
            font-weight: 300;
            line-height: 1.2;
            margin-bottom: 20px;
        }

        .hero-text h1 strong {
            font-weight: 600;
            color: #b08a7a;
        }

        .hero-text p {
            font-size: 18px;
            color: #555;
            margin-bottom: 30px;
        }

        .hero-text .city {
            font-size: 16px;
            color: #888;
            letter-spacing: 2px;
            margin-top: -10px;
            margin-bottom: 20px;
        }

        .btn {
            display: inline-block;
            padding: 14px 40px;
            background: #1e1e1e;
            color: #fff;
            text-decoration: none;
            letter-spacing: 1px;
            transition: background 0.3s;
        }

        .btn:hover {
            background: #b08a7a;
        }

        .hero-image {
            flex: 1 1 300px;
            background: #ddd8d2;
            height: 350px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            color: #5f5a55;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="80" height="80" viewBox="0 0 24 24" fill="none" stroke="%2399928a" stroke-width="1" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect><circle cx="8.5" cy="8.5" r="1.5"></circle><polyline points="21 15 16 10 5 21"></polyline></svg>');
            background-repeat: no-repeat;
            background-position: center;
            background-size: 60px;
            border-radius: 4px;
        }

        .portfolio {
            padding: 70px 0;
        }

        .section-title {
            font-size: 32px;
            font-weight: 300;
            letter-spacing: 2px;
            margin-bottom: 40px;
            text-align: center;
        }

        .section-title span {
            font-weight: 600;
            color: #b08a7a;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 25px;
        }

        .grid-item {
            background: #eeeae6;
            height: 280px;
            border-radius: 4px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #7f7871;
            font-size: 16px;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="%23b3aba2" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect><circle cx="8.5" cy="8.5" r="1.5"></circle><polyline points="21 15 16 10 5 21"></polyline></svg>');
            background-repeat: no-repeat;
            background-position: center;
            background-size: 40px;
            transition: 0.25s ease;
        }

        .grid-item:hover {
            background-color: #d6d0c8;
            transform: scale(1.02);
        }

        .blog {
            padding: 60px 0;
            border-top: 1px solid #e8e5e0;
        }

        .blog-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            margin-top: 30px;
        }

        .blog-card {
            background: #fff;
            padding: 25px;
            border-radius: 4px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.03);
            border-left: 4px solid #b08a7a;
        }

        .blog-card h3 {
            font-weight: 500;
            font-size: 20px;
            margin-bottom: 10px;
        }

        .blog-card .date {
            font-size: 13px;
            color: #999;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .blog-card p {
            margin: 12px 0 16px;
            color: #444;
        }

        .blog-card a {
            color: #b08a7a;
            text-decoration: none;
            font-weight: 500;
        }

        .blog-card a:hover {
            text-decoration: underline;
        }

        footer {
            padding: 40px 0 30px;
            border-top: 1px solid #e8e5e0;
            text-align: center;
            color: #777;
            font-size: 14px;
            letter-spacing: 1px;
        }

        .socials {
            margin-top: 15px;
        }

        .socials a {
            margin: 0 12px;
            color: #1e1e1e;
            text-decoration: none;
            font-size: 18px;
        }

        .socials a:hover {
            color: #b08a7a;
        }

        @media (max-width: 700px) {
            header {
                flex-direction: column;
                gap: 15px;
                text-align: center;
            }
            nav a {
                margin: 0 12px;
            }
            .hero-text h1 {
                font-size: 36px;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <div class="logo"><span>Юлия</span> Лутидзе</div>
            <nav>
                <a href="#">Портфолио</a>
                <a href="#">Блог</a>
                <a href="#">Обо мне</a>
                <a href="#">Контакты</a>
            </nav>
        </header>

        <section class="hero">
            <div class="hero-text">
                <h1>Ловлю свет <br><strong>и эмоции</strong></h1>
                <div class="city">📍 Волжский</div>
                <p>Привет! Я Юлия — фотограф из Волжского. Снимаю ламповые истории, love-story, семейные и творческие портреты. А ещё веду блог о съёмках и жизни за кадром.</p>
                <a href="#" class="btn">Смотреть работы</a>
            </div>
            <div class="hero-image">
                <span style="background: #fff; padding: 8px 20px; border-radius: 30px; opacity: 0.8;">Фото Юлии</span>
            </div>
        </section>

        <section class="portfolio">
            <h2 class="section-title">Последние <span>работы</span></h2>
            <div class="grid">
                <div class="grid-item">Проект «Лето»</div>
                <div class="grid-item">Love Story</div>
                <div class="grid-item">Семья</div>
                <div class="grid-item">Портрет</div>
            </div>
        </section>

        <section class="blog">
            <h2 class="section-title">Блог <span>фотографа</span></h2>
            <div class="blog-grid">
                <div class="blog-card">
                    <div class="date">5 июля 2026</div>
                    <h3>Как подготовиться к семейной съёмке</h3>
                    <p>Делимся чек-листом: локации, одежда, настроение — чтобы все были в кайфе.</p>
                    <a href="#">Читать →</a>
                </div>
                <div class="blog-card">
                    <div class="date">28 июня 2026</div>
                    <h3>Мой новый объектив 85mm</h3>
                    <p>Почему я влюбилась в это стекло и как оно меняет картинку.</p>
                    <a href="#">Читать →</a>
                </div>
                <div class="blog-card">
                    <div class="date">15 июня 2026</div>
                    <h3>Фотосессия в дождливый день</h3>
                    <p>Спойлер: дождь — это не враг, а волшебный союзник. Рассказываю, как.</p>
                    <a href="#">Читать →</a>
                </div>
            </div>
        </section>

        <footer>
            <p>© 2026 Юлия Лутидзе — фотограф и блогер из Волжского</p>
            <div class="socials">
                <a href="#">IG</a>
                <a href="#">VK</a>
                <a href="#">TG</a>
            </div>
        </footer>
    </div>

</body>
</html>
