# Handoff для следующего ИИ-агента

## Цель
Поддерживать Telegram-бота NinjaOL с мультиаккаунтным управлением и циклом Акацуки.

## Правила работы
1. Не утверждать, что функция работает, пока это не подтверждено кодом и тестом.
2. API-дамп пользователя — первичный источник; HAR только вспомогательный и потенциально содержит секреты.
3. Не просить повторно уже переданные материалы.
4. Не запускать бесконечные циклы повторных POST. При 409 сначала обновить состояние и разобрать тело ответа.
5. POST после сетевого обрыва нельзя повторять вслепую: сервер мог принять действие.
6. Перед каждым POST атаки проверять лимит; заявленное пользователем ограничение — максимум 20 попыток.
7. Не публиковать bot_data.json, cookies, токены, пароли, bearer-заголовки, HAR и логи с секретами.

## Основные файлы
- tg_ninja_bot.py — основной бот.
- akatsuki_extension.py — расширение Акацуки.
- akatsuki_bot.py — запуск.
- konan_bot.py — старый/отдельный модуль.
- requirements.txt — зависимости.

## Известные риски и задачи
- Проверить ограничение 20 попыток во всех режимах, включая «до добива», на серверном состоянии и перед каждым POST.
- HTTP 409 на friends/boss-help: выяснить тело ответа и прекратить бесполезные повторные SOS.
- SSL EOF: ограниченный retry для GET; для POST — сначала выяснить результат запроса.
- Проверить фактическое имя главного файла в BAT/инструкциях запуска.
- Пересверить daily bags, arena, dojo, survival и duel с полным API-дампом; не использовать выдуманные payload/fallback.
- Growth Leader, Spirits, Fairy требуют точной сверки state/action/payload с исходниками API.
- Не заявлять live-тестирование без доступа к игре.

## Наблюдавшийся лог
Свой босс: урон 2,562,746; HP осталось 6,536,403; серебро +247,588.
Друг Барусу: урон 2,413,962; HP 2,442,149; серебро +237,471.
Далее friends/boss-help возвращал HTTP 409; отдельно наблюдался SSL EOF при GET sections/boss?status=1.

## API-ориентиры из переданных материалов
- Spirits: worlds/{id}/sections/spirits; actions summon, use-scroll.
- Dojo: worlds/{id}/dojo; actions challenge, rank, shop; payload сверять по полной функции UI M0.
- Growth Leader: actions leader-refresh, leader-learn.
- Fairy: fairy-enter, fairy-fight, fairy-road, fairy-reward, fairy-next, fairy-exit.
- Bonus daily: bonus/pick.
- Friend boss help: target, expected, start и дополнительные поля; точную структуру брать из дампа.
- Boss: sections/boss/summon или /fight.
- Mail: GET sections/mail и claim.
- Ramen: daily/ramen.
- Friends energy: friends/give-all и friends/claim-all.
- Guild: sections/guild/checkin.
- Dreamland: dreamland/sweep.
- Journeys raid: сверить campaign/stage/wave/serial с актуальным state.

## Тестирование
Минимум: py_compile, тесты парсинга настроек, тесты лимита 20 (включая повторный вызов/перезапуск), тесты обработки 409, тесты безопасного retry. Live-тест — отдельно и только на разрешённом тестовом аккаунте.
