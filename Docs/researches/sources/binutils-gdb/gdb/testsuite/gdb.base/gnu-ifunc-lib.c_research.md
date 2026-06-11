# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gnu-ifunc-lib.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gnu-ifunc-lib.c`
Implements the GNU indirect-function resolver side. Important symbols are `gnu_ifunc`/`gnu_ifunc_resolver`, extern state `gnu_ifunc_initialized`, `resolver_hwcap`, and alternate declaration paths controlled by `IFUNC_RESOLVER_ATTR`; integration role is exposing both assembler-style and attribute-style IFUNC definitions. Risk/study note: behavior is linker/target specific, and the resolver intentionally switches targets based on mutable global state.
