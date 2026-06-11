# Research: sources/bpf-next/tools/include/nolibc/sys/stat.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/stat.h`
- Purpose: builds `statx`, `fstatat`, `stat`, `fstat`, and `lstat` around `statx(2)`.
- Important symbols: `_sys_statx`, `statx`, `fstatat`, `stat`, `fstat`, `lstat`.
- Dependencies: `../arch.h`, `../types.h`, `../sys.h`, `../sys/sysmacros.h`; kernel constants such as `AT_FDCWD`, `AT_EMPTY_PATH`, `STATX_BASIC_STATS`.
- Integration role: centralizes all file-status queries on `statx`, then translates `struct statx` into nolibc `struct stat`.
- Risks/study notes: if `__NR_statx` is unavailable, everything built on `fstatat()` fails through `__nolibc_enosys`. Translation only fills fields present in the visible mapping, so any richer `statx` metadata is discarded.
