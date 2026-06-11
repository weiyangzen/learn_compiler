# Research: sources/bpf-next/tools/include/nolibc/dirent.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/dirent.h`
Purpose: minimal directory traversal API on top of `open/getdents64/lseek/close`.

Important symbols/configuration: `struct dirent`, opaque fake `DIR`, `fdopendir`, `opendir`, `closedir`, `readdir_r`. `DIR*` is encoded as bitwise-not of fd.

Dependencies/integration: depends on `fcntl.h`, `linux/limits.h`, `linux_dirent64` from included headers, and raw `_sys_getdents64/_sys_lseek`.

Risks/study notes: `readdir_r` rewinds with `lseek` after reading one kernel dirent from a larger buffer so entries are not skipped; that is simple but inefficient. No stateful buffered `readdir` interface is provided here.
