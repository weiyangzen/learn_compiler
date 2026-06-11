# Research: sources/babeltrace/src/logging/log-api.c

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/logging/log-api.c`
Implements the low-level logging backend: TLS message buffer, date/time caching per millisecond, PID/TID formatting across platforms, colorized prefixes, `printf`/`errno`/memory-dump writers, and a final single `write()` to `stderr`. Dependencies are libc/OS APIs, GLib’s `g_strerror()`, portability shims, and the inline helpers/macros from `log-api.h`. Risks/notes: output can truncate silently because formatting writes into a fixed 16 KiB TLS buffer; thread safety relies on TLS rather than locks.
