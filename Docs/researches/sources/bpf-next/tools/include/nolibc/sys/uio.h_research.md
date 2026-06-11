# Research: sources/bpf-next/tools/include/nolibc/sys/uio.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/uio.h`
- Purpose: NOLIBC wrappers for vectored I/O syscalls `readv(2)` and `writev(2)`.
- Important symbols: `_sys_readv`, `readv`, `_sys_writev`, `writev`.
- Dependencies: `../sys.h`, `<linux/uio.h>` for `struct iovec`.
- Integration role: enables scatter/gather I/O in minimal tool binaries without libc.
- Risks/study notes: count type is `int`, matching the syscall API; validation of iovec arrays is entirely delegated to the kernel.
