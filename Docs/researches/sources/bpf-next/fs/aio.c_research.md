# Research: sources/bpf-next/fs/aio.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/aio.c`
Purpose: legacy Linux kernel AIO implementation: context setup/teardown, mmapped completion ring management, request submission/cancellation, eventfd signaling, poll/fsync helpers, and `io_*` syscalls. Key structures are `kioctx`, `aio_kiocb`, `aio_ring`, and the percpu request-availability accounting used to prevent ring overflow while reducing contention. Integration spans VFS `kiocb`, mm/mmap, workqueues, eventfd, poll waitqueues, compat syscalls, and pseudo-fs backing for the ring; risks are concurrency-heavy: RCU lifetime, page migration of ring folios, wakeup ordering, cancellation races, and user-controlled head/tail interactions.
