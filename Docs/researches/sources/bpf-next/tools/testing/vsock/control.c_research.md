# Research: sources/bpf-next/tools/testing/vsock/control.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vsock/control.c`
- Purpose: TCP-based synchronization channel used to coordinate client/server phases of vsock tests.
- Important symbols: global `control_fd`; `control_init()`, `control_cleanup()`, `control_writeln()`, `control_readln()`, `control_expectln()`, `control_writeulong()`, `control_readulong()`, `control_cmpln()`.
- Dependencies: sockets API, `getaddrinfo()`, timeout helpers, and `setsockopt_int_check()` from `util.c`.
- Integration role: prevents race conditions between peer test processes, especially around listen/connect timing and barrier synchronization.
- Risks: entire module exits on most errors instead of propagating failures; global singleton `control_fd` makes it process-global and non-reentrant.
- Study notes: `control_readln()` grows the buffer in 80-byte increments and reads one byte at a time, prioritizing simplicity over efficiency.
