# Research: sources/binutils-gdb/gas/config/te-csky_abiv1_linux.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-csky_abiv1_linux.h`
C-SKY ABIV1 Linux environment: `obj-format.h` plus `_CSKY_ABI 1`. It is a pure compile-time selector with no runtime logic visible. Study it only as an input to `#if _CSKY_ABI` branches elsewhere.
