# Research: sources/binutils-gdb/gdbsupport/run-time-clock.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/run-time-clock.h`
Purpose: chrono-compatible clock type declarations for user CPU, system CPU, and combined runtime.

Key symbols: `user_cpu_time_clock`, `system_cpu_time_clock`, `run_time_clock`, enum `run_time_scope`, `get_run_time`, `get_run_time_thread_scope_available`.

Dependencies/integration: designed for code that wants `std::chrono` interfaces without exposing platform timing APIs directly.

Risks/study notes: `user_cpu_time_clock::now` and `system_cpu_time_clock::now` are intentionally deleted to force paired retrieval via `get_run_time`.
