# Research: sources/bpf-next/arch/arm/mach-omap2/vc44xx_data.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/vc44xx_data.c`
Purpose: OMAP4 VC static data tables. Key pieces are `omap4_vc_common`, channel instances for `mpu/iva/core`, the MPU “mutant” cfg-channel flag, and shared OMAP4 voltage-state defaults. Integration role: the data backbone for generic VC init/scaling on 44xx/OMAP5 paths that reuse the 44xx channel model. Risks/study: OMAP5 reuse of OMAP4 VC shapes elsewhere means these definitions are effectively cross-generation ABI.
