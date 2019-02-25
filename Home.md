Welcome to the rsps-new wiki!
Удалить все файлы и каталоги из каталога migrations (оставить только __init__.py)
Удалить из корня проекта db.sqlite3
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py createsuperuser
python3 manage.py runserver