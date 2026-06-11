# Research: sources/bpf-next/arch/powerpc/boot/fsl-soc.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/fsl-soc.c`
Purpose: locate Freescale IMMR base from the device tree. Key symbols: `prop_buf`, `fsl_get_immr()`. Dependencies: DT lookup/translation helpers and `printf` for diagnostics. Role: shared helper used by MPC8xx/PQ2 and PCI/localbus fixup code before touching SoC registers. Risks/study: expects specific `/soc` `ranges` shape with zero child base; on mismatch returns `NULL` and callers must handle it.
