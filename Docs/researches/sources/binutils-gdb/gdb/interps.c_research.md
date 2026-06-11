# Research: sources/binutils-gdb/gdb/interps.c

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/interps.c`
- Purpose: runtime manager for GDB interpreters (CLI, MI, TUI, etc.), including factory registration, current/top-level selection, command dispatch, and cross-UI event fanout.
- Important symbols/configuration: `interp_factory_register`, `interp_lookup`, `set_top_level_interpreter`, `interp_exec`, `interpreter_exec_cmd`; persistent registries `interpreter_factories` and per-UI `interp_list`; `interps_notify_*` template-based notification wrappers.
- Dependencies: depends on `ui`, `ui_out`, event loop integration, command registration/completion, scoped restore utilities, and the `interp` base class defined in `interps.h`.
- Integration role: this is the switching layer between user interfaces and core debugger events. It ensures the top-level interpreter receives lifecycle notifications even when commands are executed through another interpreter.
- Risks: interpreter switching flushes output, suspends/resumes hooks, and mutates globals like `current_uiout` and `interpreter_p`; reentrancy or partial initialization bugs would be visible across all UIs. `-interpreter-exec` semantics are subtle because `command_interpreter` can differ from `current_interpreter`.
- Study notes: `interps_notify` plus `SWITCH_THRU_ALL_UIS()` is the broadcast path to trace when target/thread/inferior events surface in MI/CLI.
