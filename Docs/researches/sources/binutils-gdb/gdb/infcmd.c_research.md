# Research: sources/binutils-gdb/gdb/infcmd.c

Source group: `group-000321-3ad6c18155d8`
Grouped report: `Docs/researches/groups/group-000321-3ad6c18155d8_research.md`

## `sources/binutils-gdb/gdb/infcmd.c`
Purpose: main CLI implementation for inferior execution control in GDB: `run`/`start`/`starti`, `continue`, stepping (`step`/`next`/`stepi`/`nexti`), `finish`, `until`, `advance`, `jump`, signal delivery, attach/detach-adjacent helpers, environment/TTY/CWD/args handling, register display, and `info program` / `info proc`. It also owns key global execution state exported via `inferior.h`: `inferior_ptid`, `stop_stack_dummy`, `stopped_by_random_signal`, plus `finish_print`.

Important symbols/configuration:
- `ERROR_NO_INFERIOR` gates commands on `target_has_execution()`.
- Argument/launch config: `set_tty_value`, `set_args_value`, `set_cwd_value`, `get_complete_args`, `args_complete_p`, `strip_bg_char`.
- Launch flow: `kill_if_already_running`, `prepare_execution_command`, `run_command_1`, `post_create_inferior`, `setup_inferior`.
- Async/thread-state orchestration uses `scoped_disable_commit_resumed`, `scoped_finish_thread_state`, `clear_proceed_status`, `proceed`, `normal_stop`, `inferior_event_handler`.
- Step/finish are state-machine driven through `thread_fsm` subclasses: `step_command_fsm`, `until_next_fsm`, `finish_command_fsm`.
- `finish_command_fsm` captures return metadata in `return_value_info`; `get_return_value` and `print_return_value` bridge ABI-specific return conventions through `gdbarch_return_value_as_value`.
- `INIT_GDB_FILE (infcmd)` registers all CLI commands and `set/show` settings, including `set print finish`.

Dependencies/integration:
- Heavy integration with `infrun`, thread control, breakpoint machinery, frame/symbol lookup, solib loading, target async support, terminal ownership, and architecture hooks (`gdbarch_*`).
- Uses observer hooks like `gdb::observers::inferior_created`.
- `info proc` dispatches first to target-specific `target_info_proc`, then falls back to `gdbarch_info_proc`.

Risks:
- Command behavior is deeply mode-dependent (`non_stop`, reverse execution, async/background `&`, traceframe mode); regressions here can be subtle.
- `args_complete_p` is host-sensitive (`#ifndef _WIN32` for single quotes), so quoting semantics are intentionally imperfect across target/host combinations.
- `prepare_one_step` mixes line tables, inline-frame state, and ABI stepping heuristics; missing debug info and compiler bugs are explicitly worked around.
- Attach/run flows depend on correct target push/pop and stop-state transitions; misuse can leave wrong thread states or terminal ownership.

Study notes:
- `run_command_1` is the central “start inferior” path.
- The `thread_fsm` subclasses are the clearest entry points for understanding multi-event stepping/finish behavior.
- `post_create_inferior` is the shared post-attach/post-run synchronization hook: target description, stop PC, solibs, watchpoint promotion.
- Selftest coverage here is minimal: only `args_complete_p`.
