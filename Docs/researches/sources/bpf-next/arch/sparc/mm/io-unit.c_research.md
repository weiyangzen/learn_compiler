# Research: sources/bpf-next/arch/sparc/mm/io-unit.c

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/mm/io-unit.c`
SUN4D IO-UNIT DMA mapping backend. Initialization maps the external page table, clears it, installs `iounit_dma_ops`, and sets allocation bands/rotors; runtime code allocates DVMA slots from a bitmap, writes IOPTEs with `MKIOPTE`, supports scatter-gather mapping/unmapping, and has SBUS-only coherent allocation support.

Dependencies are OF platform discovery, IO-UNIT register layout, DMA resource helpers, and `mm_32.h`. Risks include the custom rotor allocation algorithm, hard size cap (`<= 256 KiB`), and the visibly incomplete `iounit_free()` placeholder for SBUS allocations.
