# Research: sources/binutils-gdb/gdb/mi/mi-main.c

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/mi/mi-main.c`
- Purpose: main implementation of GDB/MI command execution, dispatch, context switching, result/error emission, and many concrete `-exec-*`, `-data-*`, `-thread-*`, `-trace-*`, and feature-reporting commands.
- Important symbols/config: global MI state includes `mi_async`/`mi_async_1`, `current_context`, `current_command_ts`, `do_timings`, and `mi_debug_p`; `mi_async_p()` gates async behavior with `target_can_async_p()`. `INIT_GDB_FILE` registers `set/show mi-async` and deprecated `target-async` aliases.
- Dependencies: tightly coupled to interpreter/UI (`mi_interp`, `ui_out`, `mi_out_put`), target/inferior control (`continue_1`, `interrupt_target_1`, `target_read`, `write_memory_with_notification`), frame/register/value printers, tracepoint APIs, and OS/process enumeration via `osdata`.
- Integration role: this is the MI control plane between parsed MI input (`mi_parse`) and core GDB services. `captured_mi_execute_command` and `mi_execute_command` own tokenized output records (`^done`, `^error`, `^connected`, async `+download`) and preserve MI semantics even when commands delegate to CLI.
- Risks: many MI commands still route through CLI wrappers (`mi_execute_async_cli_command` / `mi_execute_cli_command`), so MI behavior can inherit CLI quirks; several commands depend on mutable global context; option validation is strict but stateful interactions (`--all`, `--thread-group`, `--thread`, frame/language overrides) are easy regression points.
- Study notes: focus first on `mi_cmd_execute`, `mi_execute_command`, `mi_cmd_exec_continue`, register/memory commands, and `user_selected_context`; these explain most MI scoping, notification suppression, and result formatting behavior.
