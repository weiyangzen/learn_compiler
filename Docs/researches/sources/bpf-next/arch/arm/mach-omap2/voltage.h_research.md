# Research: sources/bpf-next/arch/arm/mach-omap2/voltage.h

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/voltage.h`
Purpose: core voltage-domain type definitions and public APIs. Important structures are `struct voltagedomain`, `struct omap_voltdm_pmic`, `struct omap_vfsm_instance`, `struct omap_vp_param`, and `struct omap_vc_param`; it also exposes per-family init entrypoints and min/max constants used by VP data. Integration role: umbrella header connecting VC, VP, PMIC conversion callbacks, register accessors, and OPP voltage tables. Risks/study: `sys_clk` is a name/rate union, so init phases must respect the name-then-rate lifecycle.
