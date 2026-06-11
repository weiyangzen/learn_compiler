# Research: sources/bpf-next/arch/arm/mach-omap2/cm2_44xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm2_44xx.h`
OMAP44xx CM2 base, instance, and clockdomain register offsets for the non-CM1 partition. It is heavily referenced by the OMAP4 data file to fill `cm_inst`/`clkdm_offs` and by backend code that computes absolute register addresses. Study note: offsets like `L4SEC_CDOFFS` are not contiguous with the main `L4PER` block, so callers must treat them as exact hardware constants.
