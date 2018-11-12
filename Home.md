Welcome to the fixerio-data-import-present wiki!

Backend is capable of importing fixer.io free account currency rates data to database and running simple server for getting of these data.
Backend already contains database with loaded currency data from 2017.
Frontent can currently present only data from 2017.

Run backend.startup as module from parent dir.
'requests' library is required.
If you want to load new data from fixer.io than please set your key as IMPORT_ACCESS_KEY value in config.py. And set START_CREATE_CLEAR_DB and START_IMPORT_DATA to True.