# Research: sources/bpf-next/include/linux/bcma/bcma_driver_mips.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcma/bcma_driver_mips.h`
- Purpose: register map and driver state for the BCMA MIPS core.
- Important symbols: interrupt-routing bitfields in `BCMA_MIPS_IPSFLAG`, MIPS 74K core register offsets, OOB select registers, `struct bcma_drv_mips`, and `bcma_cpu_clock()`.
- Dependencies: BCMA device forward declaration.
- Integration role: SoC support and interrupt setup code use this to route BCMA backplane flags onto MIPS interrupt lines and manage the CPU core block.
- Risks: pure hardware mapping; interrupt-routing masks/shifts are easy to misuse.
- Study notes: useful primarily when reading BCMA MIPS setup code; the header itself provides the register vocabulary and minimal state flags.
