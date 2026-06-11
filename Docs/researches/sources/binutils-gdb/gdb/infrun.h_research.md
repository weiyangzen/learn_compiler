# Research: sources/binutils-gdb/gdb/infrun.h

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/infrun.h`
- Purpose: central run-control interface for GDB inferior execution; declares execution state flags, stop/resume APIs, signal policy hooks, UI notification hooks, and commit-resume RAII helpers.
- Important symbols/configuration: `debug_infrun` plus `infrun_debug_printf`/scoped debug macros; user-facing globals like `stop_on_solib_events`, `sched_multi`, `step_stop_if_no_debug`, `non_stop`, `disable_randomization`; execution state via `execution_direction`, `get_stop_id()`, cached `target_wait` status helpers, and `global_thread_step_over_list`.
- Dependencies: ties together thread/process abstractions (`thread_info`, `process_stratum_target`), frames/symtabs (`frame_info_ptr`, `symtab_and_line`), signals, wait statuses, breakpoint stepping, UI/output, and observer/interpreter notifications.
- Integration role: this header is the public seam between infrun implementation and the rest of GDB; callers clear and set proceed state, compute user-visible resume sets, stop/restart inferiors, update signal handling, and notify UIs/interpreters after real stops.
- Risks: large mutable global surface means subtle state coupling; cached last-wait status and “user visible vs actual resumed threads” distinction can cause correctness issues if callers mix internal stepping-off behavior with frontend-visible state.
- Study notes: `scoped_disable_commit_resumed`/`scoped_enable_commit_resumed` are key to understanding deferred resume commit semantics across stacked targets; comments document an important nesting contract and exception-safety constraint.
