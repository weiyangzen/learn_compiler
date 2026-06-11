# Research: sources/bpf-next/arch/powerpc/include/asm/dbdma.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/dbdma.h`
Purpose: hardware definitions for Apple descriptor-based DMA controllers used on Power Macintosh systems. It includes register layouts, command formats, and stop/reset macros.
Key symbols/config: `struct dbdma_regs`, `struct dbdma_cmd`, control/status bits (`RUN`, `ACTIVE`, etc.), command/key/interrupt/branch/wait encodings, `DBDMA_DO_STOP`, `DBDMA_DO_RESET`.
Integration/risk/study: Endianness is explicit: register block and command fields are little-endian. The stop/reset macros busy-wait on hardware state and are important for driver sequencing.
