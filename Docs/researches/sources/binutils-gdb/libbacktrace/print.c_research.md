# Research: sources/binutils-gdb/libbacktrace/print.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/print.c`
- Purpose: convenience API to print the current backtrace to a `FILE *`.
- Important symbols: `struct print_data`, `print_callback`, local `error_callback`, `backtrace_print`.
- Key behavior: wraps `backtrace_full`, skips one extra frame to omit `backtrace_print` itself, and renders `pc`, `function`, `filename`, and `lineno` with `???` fallbacks.
- Dependencies: stdio, `strerror`, `backtrace_full`, `backtrace_state->filename`.
- Integration role: user-facing diagnostic helper built atop the general callback API.
- Risks: formatting is fixed and simple; errors are printed to `stderr`, not the target stream; no attempt at async-signal safety.
- Study notes: demonstrates intended public consumption of `backtrace_full`.
