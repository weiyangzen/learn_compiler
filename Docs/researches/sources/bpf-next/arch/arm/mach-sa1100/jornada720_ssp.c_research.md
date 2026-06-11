# Research: sources/bpf-next/arch/arm/mach-sa1100/jornada720_ssp.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/jornada720_ssp.c`
Board-specific SSP transport driver for Jornada’s MCU, layered on the generic SA1100 SSP core. Important symbols are `jornada_ssp_reverse()`, `jornada_ssp_byte()`, `jornada_ssp_inout()`, and the platform driver probe fallback path; risks include polling on raw GPIO10/GPIO25, ad-hoc timeout handling, and an `inline` exported symbol pattern that is unusual and worth verifying in build context.
