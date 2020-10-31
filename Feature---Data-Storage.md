First thought is to use a sqlite db and keep everything simple and local.

Also considering using a cloud db (redshift, snowflake). Still weighting the pros/cons.

Current schema brainstorm:

Either way, use sqlalchemy models to make transactions easier. 

db: DEWEY

tables:
    * tasks (tasks go in cards)
    * lists (lists go in boards)
    * cards (cards hold tasks and go in lists)

tasks are specified by dewey - custimizations
cards have attributes from trello

cards have attributes from trello which will be stored in `DEWEY.card`. 
tasks have additional customizations which will be stored in `DEWEY.task`.
lists have attributes from trello which will be stored in `DEWEY.list`.

Starting Schema:
user_id -> board_id -> list_id -> [card_id - task_id]