# Research: sources/binutils-gdb/gdb/sparc64-netbsd-nat.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc64-netbsd-nat.c`
NetBSD/sparc64 native glue handling both 32-bit and 64-bit inferiors. It switches supply/collect helpers and register-membership predicates based on `gdbarch_ptr_bit`, registers a generic ptrace target, and adds `bsd-kvm` PCB reconstruction via `sparc64nbsd_supply_pcb`. Study note: this is a rare place where runtime inferior bitness, not just build target, selects low-level ptrace/core layout behavior.
