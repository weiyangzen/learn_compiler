# Research: sources/binutils-gdb/gdb/syscalls/loongarch-linux.xml

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/loongarch-linux.xml`
Generated LoongArch Linux syscall table with numeric mappings and `groups`. It starts at syscall 0 with modern-style numbering and includes current Linux features such as `pidfd_*`, `io_uring_*`, `mount_setattr`, `landlock_*`, `futex_waitv`, `mseal`, and xattr-at variants; unlike older ABIs, it mostly lacks historic compatibility clutter. Dependencies are `<sys/syscall.h>`, `gdb-syscalls.dtd`, and the same group taxonomy pattern seen in other Linux outputs. Integration role is the LoongArch target’s syscall metadata source inside GDB. Risks are visible around architecture-specific oddities: `arch_specific_syscall` and trailing `syscalls` are opaque names with no grouping, and `fstatat` lacks a `groups` tag even though nearby file syscalls have one, which may indicate an unmapped default.
