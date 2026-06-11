# Research: sources/bpf-next/arch/s390/include/asm/itcw.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/itcw.h`
Declaration-only API for incrementally constructing FCX-enabled transport control words. Exposes size calculation, initialization, DCW/TIDAW append, direct data setup, and finalization around opaque `struct itcw`. Integration is with `asm/fcx.h` I/O control-block types; study note is that buffer layout rules and bounds checking live elsewhere.
