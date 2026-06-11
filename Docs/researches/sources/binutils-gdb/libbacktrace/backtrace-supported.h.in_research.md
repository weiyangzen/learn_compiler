# Research: sources/binutils-gdb/libbacktrace/backtrace-supported.h.in

Source group: `group-000508-9c2c02494b73`
Grouped report: `Docs/researches/groups/group-000508-9c2c02494b73_research.md`

## `sources/binutils-gdb/libbacktrace/backtrace-supported.h.in`
- Configure-time template for a generated public capability header. It lets consumers inspect whether this particular libbacktrace build can provide supported backtraces, whether it uses malloc, whether threads are supported, and whether variable symbol lookup is supported.
- Important generated macros: `BACKTRACE_SUPPORTED`, `BACKTRACE_USES_MALLOC`, `BACKTRACE_SUPPORTS_THREADS`, `BACKTRACE_SUPPORTS_DATA`.
- Integration role: tests such as `allocfail.c` and `btest.c` compile-time gate behavior on these macros. This header is the bridge between Autoconf feature detection and public API consumers.
- The comments are semantically important: `BACKTRACE_USES_MALLOC` is explicitly about safety of routines like `backtrace`/`backtrace_pcinfo`, not `backtrace_simple` and not `backtrace_print`; `BACKTRACE_SUPPORTS_THREADS` constrains the `threaded` argument to `backtrace_create_state`.
- Risks/study notes: these are build-specific, not platform-absolute, capabilities. Any analysis of behavior must distinguish “API exists” from “this configured build advertises support.”
