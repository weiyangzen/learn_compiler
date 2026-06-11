# Research: sources/bpf-next/arch/sparc/kernel/of_device_common.h

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/of_device_common.h`
Purpose: header for OF bus translation helpers and shared translator interface. Important symbols are `of_read_addr()`, `struct of_bus`, `OF_MAX_ADDR_CELLS`, and prototypes for default/SBUS mapping helpers. Dependencies are device-tree cell encoding and the C files that provide implementations. Integration role: formalizes the per-bus translator contract used by both `of_device_32.c` and `of_device_64.c`. Study note: `of_read_addr()` is the core primitive for interpreting multi-cell big-endian-style address tuples into a `u64`.
