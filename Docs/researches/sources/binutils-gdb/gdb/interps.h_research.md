# Research: sources/binutils-gdb/gdb/interps.h

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/interps.h`
- Purpose: declares the interpreter abstraction and public interpreter-management APIs.
- Important symbols/configuration: abstract class `interp` with lifecycle (`init`, `resume`, `suspend`), execution (`exec`), output (`interp_ui_out`, `get_stdout`/`stderr`/`stdlog`/`stdtarg`), event-loop hook (`do_one_event`), capability flags (`supports_command_editing`, `supports_new_ui`), and many notification virtuals (`on_normal_stop`, `on_target_resumed`, `on_breakpoint_*`, etc.).
- Dependencies: uses intrusive lists for per-UI interpreter ownership, event-loop APIs, UI file abstractions, symbols/breakpoints/inferiors/solibs/trace state variables, and `user_selected_what`.
- Integration role: provides the base contract each interpreter implementation must satisfy and the notification surface used by core subsystems to report debugger state changes.
- Risks: many notification methods default to no-op, so missing overrides can silently drop user-visible behavior. `scoped_restore_interp` assumes a valid previous interpreter and restores by name lookup, so lifecycle ordering matters.
- Study notes: output ownership is interpreter-centric, then forwarded to UI channels; this explains why switching interpreters also swaps `current_uiout` and may affect paging/logging behavior.
