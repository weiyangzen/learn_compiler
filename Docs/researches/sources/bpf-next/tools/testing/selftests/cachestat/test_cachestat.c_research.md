# Research: sources/bpf-next/tools/testing/selftests/cachestat/test_cachestat.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cachestat/test_cachestat.c`
- Purpose: syscall-level validation of `cachestat` across device files, regular files, shmem, mmap-backed writes, and `fsync`.
- Important symbols: `test_cachestat()` is the central syscall exerciser; `write_exactly()` fills files with random data; `run_cachestat_test()` covers shmem and mmap cases over a selected range; `print_cachestat()` logs the returned counters.
- Dependencies: `__NR_cachestat`, `struct cachestat`, `struct cachestat_range`, tmpfs detection via `statfs`, POSIX shm, mmap.
- Integration role: checks basic ABI/error handling (`EBADF`, `ENOSYS`) and coarse accounting invariants like `nr_cache + nr_evicted == num_pages`.
- Risks: tests accept broad invariants rather than exact per-counter values; temporary object cleanup is uneven (`run_cachestat_test()` unlinks shm unconditionally, even for the plain-file case).
- Study notes: the file is testing ABI survivability and high-level accounting consistency, not exact reclaim semantics.
