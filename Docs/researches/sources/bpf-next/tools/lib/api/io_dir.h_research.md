# Research: sources/bpf-next/tools/lib/api/io_dir.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/io_dir.h`
- Purpose: header-only low-level directory iteration wrapper around `getdents64`.
- Important symbols: arch fallback `SYS_getdents64` numbers, `perf_getdents64()`, `struct io_dirent64`, `struct io_dir`, `io_dir__init/rewinddir/readdir/is_dir`.
- Dependencies: direct syscall interface, dirent/stat constants, `bool`.
- Integration role: fast directory scanning without libc `DIR*` overhead, useful in performance-sensitive tools.
- Risks: hardcoded syscall numbers are architecture-sensitive maintenance points; internal buffer only holds four `io_dirent64` objects worth of bytes, so refill frequency is high; `io_dir__is_dir` mutates `d_type`.
- Study notes: handles `DT_UNKNOWN` by `fstatat`, which is essential for portable directory type checks on some filesystems.
