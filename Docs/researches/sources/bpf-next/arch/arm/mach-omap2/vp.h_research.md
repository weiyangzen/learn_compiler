# Research: sources/bpf-next/arch/arm/mach-omap2/vp.h

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/vp.h`
Purpose: VP shared types/constants/API. Key types are `struct omap_vp_ops`, `struct omap_vp_common`, and `struct omap_vp_instance`; it exports per-SoC VP instances/params and scaling/control functions. Integration role: compile-time contract between generic VP logic, SoC VP data tables, and voltage domains. Risks/study: similar to VC, register offsets are `u8` and masks/shifts are packed, so TRM alignment matters.
