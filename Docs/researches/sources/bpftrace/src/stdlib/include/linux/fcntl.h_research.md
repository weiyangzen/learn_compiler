# Research: sources/bpftrace/src/stdlib/include/linux/fcntl.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/fcntl.h`
- Purpose: Linux UAPI extensions around file-control operations and `*at()` flags beyond generic libc `fcntl.h`.
- Important symbols: Linux-specific `F_*` ops (`F_SETLEASE`, `F_ADD_SEALS`, `F_GET_RW_HINT`, etc.), seal bits (`F_SEAL_*`), write-life hints (`RWH_*`), directory notification flags (`DN_*`), `AT_FDCWD`, generic `AT_*` path-resolution flags, rename flags, handle flags, and `AT_EXECVE_CHECK`.
- Dependencies: `asm/fcntl.h` and `linux/openat2.h`.
- Integration role: ABI constants for syscalls and ioctl-like `fcntl` commands, especially advanced open/path and memfd-style features.
- Risks/study notes: several `AT_*` values intentionally overlap across syscalls and are documented as undefined behavior if used with the wrong call; userspace parsers must not treat all `AT_*` bits as globally meaningful.
