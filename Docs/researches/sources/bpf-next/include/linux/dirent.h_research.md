# Research: sources/bpf-next/include/linux/dirent.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dirent.h`
Purpose: kernel definition of the 64-bit directory entry layout used by getdents-style interfaces.

Important symbols: `struct linux_dirent64` with `d_ino`, `d_off`, `d_reclen`, `d_type`, and flexible `d_name[]`. There are no helper functions or config branches.

Integration role: filesystem/syscall code can share the exact ABI layout from one place. Risk is ABI sensitivity: field sizes and ordering must remain stable.

Study notes: this file is intentionally tiny and purely structural.
