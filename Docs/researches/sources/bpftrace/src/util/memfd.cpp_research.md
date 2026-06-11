# Research: sources/bpftrace/src/util/memfd.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/memfd.cpp`
Implements `MemFd`, an RAII wrapper around `memfd_create` with full-read and full-write helpers returning `Result`. Depends on `SystemError` and POSIX fd/syscall APIs. Integration role: anonymous in-memory files for tool/library interop. Risks: `write_all()` performs a single `write()` and treats short writes as failure rather than retrying; `read_all()` relies on `fstat` size snapshots.
