# Research: sources/binutils-gdb/include/aout/host.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/include/aout/host.h`
Very small host-parameter header that provides `SEGMENT_SIZE` defaults for a.out hosts such as `pyr` and `is68k` if not defined elsewhere. Its role is to feed layout macros in other a.out headers; the study note is that it is intentionally incomplete and relies on target code to define missing cases.
