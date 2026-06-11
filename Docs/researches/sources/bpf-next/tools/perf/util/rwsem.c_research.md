# Research: sources/bpf-next/tools/perf/util/rwsem.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/rwsem.c`
- Purpose: perf-side read/write semaphore wrapper over `pthread_rwlock_t`, with optional mutex-based error-check mode.
- Important symbols: `init_rwsem()`, `exit_rwsem()`, `down_read/up_read()`, `down_write/up_write()`.
- Dependencies/config: controlled by `RWS_ERRORCHECK` macro and `perf_singlethreaded` global; annotated with thread-safety suppression macros.
- Integration role: provides a single synchronization abstraction that can become a plain mutex for debugging or a no-op in single-threaded mode.
- Risks: in `perf_singlethreaded` mode locking silently disappears; error-check mode collapses read/write distinction into exclusive mutex semantics, changing performance and behavior characteristics for debugging.
- Study notes: the wrapper is intentionally thin; all policy comes from compile-time macro and global runtime flag.
