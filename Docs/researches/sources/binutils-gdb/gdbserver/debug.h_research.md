# Research: sources/binutils-gdb/gdbserver/debug.h

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/debug.h`
- Declares gdbserver debug controls and convenience macros for remote/thread logging.
- Important symbols: `remote_debug`, `suppressed_remote_debug`, `debug_threads`, `debug_timestamp`, `debug_set_output`, `debug_flush`, `debug_write`, `suppress_next_putpkt_log`, plus macros `remote_debug_printf`, `threads_debug_printf`, and `THREADS_SCOPED_DEBUG_ENTER_EXIT`.
- Depends on shared debug helpers from `gdbsupport/common-debug.h` for `debug_prefixed_printf_cond` and `scoped_debug_enter_exit`; also exposes `using_threads` from elsewhere.
- Integration role: lightweight front door used throughout server code to gate subsystem-specific tracing without manually checking booleans at each callsite.
- Risks/study notes: `suppressed_remote_debug` semantics are “next packet only”; callers must understand it is reset by logging code elsewhere, not here.
