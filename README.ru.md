<div align="center">

<img src="docs/icon.png" width="112" alt="Task Flow">

# Task Flow

**Задачи, команда, клиенты и деньги в одном приватном приложении для Windows и macOS**

<a href="https://github.com/ucamcenter/task-flow-releases/releases/latest"><img src="https://img.shields.io/github/v/release/ucamcenter/task-flow-releases?style=for-the-badge&color=0071E3&label=version" alt="version"></a> <a href="https://github.com/ucamcenter/task-flow-releases/releases"><img src="https://img.shields.io/github/downloads/ucamcenter/task-flow-releases/total?style=for-the-badge&color=34C759&label=downloads" alt="downloads"></a> <img src="https://hits.sh/github.com/ucamcenter/task-flow-releases.svg?style=for-the-badge&label=views&color=AF52DE" alt="views"> <a href="https://github.com/ucamcenter/task-flow-releases/stargazers"><img src="https://img.shields.io/github/stars/ucamcenter/task-flow-releases?style=for-the-badge&color=FF9500&label=stars" alt="stars"></a> <img src="https://img.shields.io/github/release-date/ucamcenter/task-flow-releases?style=for-the-badge&color=555&label=released" alt="released"> <img src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows-555?style=for-the-badge" alt="macOS · Windows">

[English](README.md) · [Română](README.ro.md) · [Español](README.es.md) · **Русский**

<a href="https://github.com/ucamcenter/task-flow-releases/releases/latest"><img src="https://img.shields.io/badge/Скачать%20для%20macOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Скачать для macOS"></a>
<a href="https://github.com/ucamcenter/task-flow-releases/releases/latest"><img src="https://img.shields.io/badge/Скачать%20для%20Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Скачать для Windows"></a>

🌐 [ucam-center.com](https://ucam-center.com/ru/) · 🧰 [Другие программы](https://ucam-center.com/ru/programs/)

<img src="docs/screenshots/home.png" alt="Task Flow" width="100%">

</div>

## ✨ Что нового в 2.2

- **Исправление для macOS** — скачанное отсюда приложение снова открывается (2.1.0 могла определяться как «повреждённая»).
- **Аккуратная вкладка «Информация»** — «О программе» и руководство рядом, контакты ниже, в цвете вашей темы.
- **«Powered by UCAM CENTER»** внизу теперь открывает [ucam-center.com/ru/programs](https://ucam-center.com/ru/programs/).

### Также из 2.1

- **Команда** — карточки сотрудников, которым вы ставите задачи, и проектов: прогресс, оплаты и свой Telegram-чат у каждого проекта.
- **Задачи приходят людям в Telegram** — новая задача уходит лично исполнителю, в чат проекта или туда и туда; о выполненных задачах можно сообщать в чат.
- **Личные списки по утрам** — каждый сотрудник получает свои задачи на сегодня, без сумм.
- **Быстрый поиск** — Cmd/Ctrl+K находит задачи, компании, контакты, сотрудников и проекты.
- **Карточки компаний и контактов** — логотип, телефон, почта, сайт, Telegram, оценка; представители автоматически становятся контактами.

## 🚀 Возможности

- ✅ **Задачи** с проектами, компаниями, приоритетами, сроками, исполнителями, чек-листами и оплатой
- 👥 **Команда и проекты** — карточки сотрудников, роли, Telegram и чаты проектов
- 🏢 **Компании и контакты** — рейтинг по выручке и неоплаченные задачи
- 💰 **Расходы, бюджет и отчёты** — за месяц, год или любой период, TXT или сразу в Telegram
- 💱 **15 валют** с ежедневным курсом для любой пары
- 🤖 **Telegram-бот** — задачи на день, недельные и месячные отчёты, несколько чатов, личные сообщения
- 🔒 **Приватно** — данные хранятся на вашем компьютере или на вашем зашифрованном сервере; без аккаунта и чужого облака
- 🌍 **5 языков** — English, Español, Română, Русский, Українська · светлая и тёмная темы

## 🖼 Скриншоты

<table>
<tr><td align="center"><img src="docs/screenshots/tasks.png" alt="Задачи"><br><sub>Задачи</sub></td><td align="center"><img src="docs/screenshots/team.png" alt="Команда"><br><sub>Команда</sub></td></tr>
<tr><td align="center"><img src="docs/screenshots/projects.png" alt="Проекты"><br><sub>Проекты</sub></td><td align="center"><img src="docs/screenshots/companies.png" alt="Компании"><br><sub>Компании</sub></td></tr>
<tr><td align="center"><img src="docs/screenshots/search.png" alt="Быстрый поиск"><br><sub>Быстрый поиск</sub></td><td align="center"><img src="docs/screenshots/telegram.png" alt="Telegram"><br><sub>Telegram</sub></td></tr>
<tr><td align="center" colspan="2"><img src="docs/screenshots/team-dark.png" alt="Тёмная тема" width="60%"><br><sub>Тёмная тема</sub></td></tr>
</table>

## ⬇️ Скачать

| Система | Файл |
|---|---|
| macOS (Apple Silicon и Intel) | [`TaskFlow-<version>-mac.dmg`](https://github.com/ucamcenter/task-flow-releases/releases/latest) |
| Windows 10/11 (64-бит) | [`TaskFlow-<version>-windows-setup.exe`](https://github.com/ucamcenter/task-flow-releases/releases/latest) |

### Первый запуск

Установщики пока не подписаны платными сертификатами, поэтому система один раз спросит разрешение:

- **macOS:** откройте приложение, нажмите «Готово», затем Системные настройки → Конфиденциальность и безопасность → **Всё равно открыть**. Или в Терминале:
  ```bash
  xattr -dr com.apple.quarantine "/Applications/Task Flow.app"
  ```
- **Windows:** в окне «Система Windows защитила ваш компьютер» нажмите **Подробнее → Выполнить в любом случае**.

### Обновления и руководство

Настройки → Информация показывают, когда вышла новая версия, и обновляют в один клик; данные сохраняются. Пошаговое руководство на пяти языках встроено в приложение (Настройки → Информация → «Руководство»). Пользуетесь своим сервером? Обновите `server.js` до версии 3 для нескольких чатов и личных сообщений.

## 📬 Контакты

- 🌐 [ucam-center.com](https://ucam-center.com/ru/) · [Другие программы](https://ucam-center.com/ru/programs/)
- ✉️ [support@ucam-center.com](mailto:support@ucam-center.com)
- 🐙 [github.com/ucamcenter](https://github.com/ucamcenter)

<div align="center"><sub>Powered by <a href="https://ucam-center.com/ru/"><b>UCAM CENTER</b></a></sub></div>
