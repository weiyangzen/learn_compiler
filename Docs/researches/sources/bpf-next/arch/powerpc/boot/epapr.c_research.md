# Research: sources/bpf-next/arch/powerpc/boot/epapr.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/epapr.c`
Purpose: bootwrapper path for ePAPR-compliant firmware. Key symbols: `EPAPR_SMAGIC`, `EPAPR_EMAGIC`, `epapr_magic`, `ima_size`, `fdt_addr`, `platform_fixups()`, `epapr_platform_init()`. Dependencies: `libfdt`, allocator, FDT init, serial console. Role: validates the ePAPR boot register contract, uses the supplied FDT directly, and warns if image or DT lie outside the IMA. Risks/study: reserve entries are explicitly unprocessed; failures are mostly warnings unless magic is wrong.
