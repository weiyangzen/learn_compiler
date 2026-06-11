# Research: sources/binutils-gdb/gas/config/te-csky_abiv1.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-csky_abiv1.h`
C-SKY ABI selector for bare-metal builds: it includes `obj-format.h` and defines `_CSKY_ABI 1`. The notable detail is the comment mismatch, which says “ABIV2 bare-metal targets” despite the filename/macro selecting ABI v1. That mismatch is a documentation risk when tracing ABI-dependent code paths.
