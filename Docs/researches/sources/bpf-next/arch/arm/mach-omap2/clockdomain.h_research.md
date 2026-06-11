# Research: sources/bpf-next/arch/arm/mach-omap2/clockdomain.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clockdomain.h`
Public contract for the clockdomain layer: defines capability flags, `struct clockdomain`, dependency descriptors, autodeps, and the `struct clkdm_ops` ABI that SoC backends must fill. Important fields are `pwrdm`, `dep_bit`, `prcm_partition/cm_inst/clkdm_offs`, `wkdep_srcs`, `sleepdep_srcs`, `usecount`, and `forcewake_count`; these encode both topology and register addressing. Study note: the framework mixes name-based static data with runtime pointer resolution through unions, so most SoC data files intentionally initialize only `.name` members and rely on later fixup.
