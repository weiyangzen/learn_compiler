# Research: sources/binutils-gdb/gdb/ui.c

Source group: `group-000397-fe418bd402a1`
Grouped report: `Docs/researches/groups/group-000397-fe418bd402a1_research.md`

## `sources/binutils-gdb/gdb/ui.c`
Implements multi-UI management for GDB: UI object construction/destruction, stdin event dispatch, per-UI stream setup, and the `new-ui` command for spawning another interpreter on another terminal. Key symbols are globals `main_ui/current_ui/ui_list`, `ui::register_file_handler`, `stdin_event_handler`, `open_terminal_stream`, and `new_ui_command`; dependencies include the event loop, interpreter framework, pager/logging streams, and top-level command flow, with risks around descriptor lifetime, switching `current_ui` during async events, and cleanup when a secondary UI input dies.
