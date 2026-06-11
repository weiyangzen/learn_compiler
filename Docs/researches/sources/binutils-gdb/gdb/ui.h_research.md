# Research: sources/binutils-gdb/gdb/ui.h

Source group: `group-000397-fe418bd402a1`
Grouped report: `Docs/researches/groups/group-000397-fe418bd402a1_research.md`

## `sources/binutils-gdb/gdb/ui.h`
Declares the `ui` object model that packages per-interface readline/interpreter state, stdio/ui_file streams, prompt state, and event-loop registration. Important pieces are `prompt_state`, global UI pointers/lists, the `ui` struct fields, passthrough `ui_file` adapters bound to `current_ui`, and iteration helpers `SWITCH_THRU_ALL_UIS` / `all_uis`; integration role is central runtime state for all frontends, and the biggest study point is how “global-looking” stream access is actually current-UI-indirected.
