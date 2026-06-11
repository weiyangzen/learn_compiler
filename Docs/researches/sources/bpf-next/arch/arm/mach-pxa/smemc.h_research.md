# Research: sources/bpf-next/arch/arm/mach-pxa/smemc.h

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/smemc.h`
Defines SMEMC virtual register addresses and bitfields for PXA2xx/PXA3xx SDRAM/static-memory control, plus convenience macros for PCMCIA timing registers. This header is binary-tooling relevant because assembly/C suspend code hard-codes these offsets; any mismatch breaks low-level power or memory-controller setup.
