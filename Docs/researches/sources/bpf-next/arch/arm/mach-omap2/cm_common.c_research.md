# Research: sources/bpf-next/arch/arm/mach-omap2/cm_common.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm_common.c`
Common CM registration and DT-driven initialization layer: stores the active `cm_ll_data`, exposes uniform wrappers, maps `cm_base`/`cm2_base`, and ties compatible strings to backend init records in `omap_cm_dt_match_table`. Integration role is central: every SoC backend registers here, and later clock/provider code calls these wrappers instead of SoC-specific functions directly. Risks/study notes: `cm_register()` is single-owner, so init ordering matters; `omap2_cm_base_init()` conditionally invokes backend init based on mapping availability, and any mismatch between DT compatibles and expected instance layout will break all later MMIO helpers.
