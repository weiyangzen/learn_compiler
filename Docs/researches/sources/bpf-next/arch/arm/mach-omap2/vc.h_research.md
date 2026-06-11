# Research: sources/bpf-next/arch/arm/mach-omap2/vc.h

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/vc.h`
Purpose: shared VC register-layout/types and API declarations. Key types are `struct omap_vc_common` and `struct omap_vc_channel`, with flags `OMAP_VC_CHANNEL_DEFAULT` and `OMAP_VC_CHANNEL_CFG_MUTANT`; it also exports per-SoC channel/parameter instances and VC scaling APIs. Integration role: contract between generic VC code, SoC data tables, and voltage-domain definitions. Risks/study: many fields are masks/shifts packed into `u8`, so register-offset/bitfield width assumptions are part of the ABI.
