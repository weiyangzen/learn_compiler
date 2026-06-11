# Research: sources/binutils-gdb/gdb/bt-utils.c

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/bt-utils.c`
- Purpose: Async-signal-safe support for printing an internal backtrace of GDB itself, typically on crashes or fatal internal errors.
- Important symbols/configuration:
  - `gdb_internal_backtrace_set_cmd` enforces compile-time support for any boolean setting that enables internal backtraces.
  - `sig_write` writes to `gdb_stderr` if available, otherwise raw fd `2`.
  - Backtrace backend is selected at compile time:
    - `libbacktrace` path: `libbacktrace_error`, `libbacktrace_print`, `gdb_internal_backtrace_1`.
    - `execinfo` path: `backtrace`/`backtrace_symbols_fd`.
  - `gdb_internal_backtrace_init_str` initializes a translatable header string.
  - `gdb_internal_backtrace` guards on `current_ui` and emits header/body/footer if support exists.
- Dependencies:
  - UI/CLI command framework, async-safe stream support, and optionally `libbacktrace` or `execinfo`.
- Integration role:
  - Provides the low-level implementation behind “print GDB’s own stack” diagnostics and reusable set-command validation.
- Risks:
  - Async-signal-safety is best-effort and backend-sensitive; any non-safe dependency here is dangerous.
  - `libbacktrace_print` stops on `"main"`, which truncates intentionally.
  - If no compile-time support is present, callers must tolerate no-op behavior except for set-command rejection.
- Study notes:
  - The compile-time macros in the header are essential to understand which code paths even exist.
  - This file is about GDB process diagnostics, not inferior backtraces.
