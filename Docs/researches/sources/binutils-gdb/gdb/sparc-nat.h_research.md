# Research: sources/binutils-gdb/gdb/sparc-nat.h

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-nat.h`
Declares the shared SPARC native globals, helpers, StackGhost transfer hook, and `sparc_target<BaseTarget>` mixin template. The template centralizes fetch/store/xfer override logic so OS-specific nat targets can inherit generic SPARC behavior while adding platform methods. Study note: this header makes the architecture/OS split explicit: per-OS files mainly configure maps/function pointers, while generic ptrace/register-window logic stays in `sparc-nat.c`.
