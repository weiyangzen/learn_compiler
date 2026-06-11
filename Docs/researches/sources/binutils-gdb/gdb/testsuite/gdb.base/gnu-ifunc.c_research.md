# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gnu-ifunc.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gnu-ifunc.c`
Main IFUNC driver. It defines `init_stub`, mutable state `gnu_ifunc_initialized`, `resolver_hwcap`, helper `gnu_ifunc_pre`, then calls external `gnu_ifunc` twice with breakpoint comments to verify resolver behavior before/after initialization. Risk is toolchain dependence on IFUNC semantics.
