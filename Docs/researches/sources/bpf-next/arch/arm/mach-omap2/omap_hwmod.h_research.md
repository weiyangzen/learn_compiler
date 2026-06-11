# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod.h

Source group: `group-000704-b6b8cd4d96cd`
Grouped report: `Docs/researches/groups/group-000704-b6b8cd4d96cd_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod.h`
- Purpose: public/private schema for hwmod descriptions. It defines capability flags, idle/reset semantics, per-SoC PRCM metadata, OCP interface records, and exported APIs used by SoC data files and the hwmod core.
- Important symbols: `struct omap_hwmod`, `struct omap_hwmod_class`, `struct omap_hwmod_class_sysconfig`, `struct omap_hwmod_ocp_if`, `struct omap_hwmod_rst_info`, `struct omap_hwmod_opt_clk`; state constants `_HWMOD_STATE_*`; behavioral flags like `HWMOD_SWSUP_SIDLE`, `HWMOD_CONTROL_OPT_CLKS_IN_RESET`, `HWMOD_NO_IDLE`, `HWMOD_CLKDM_NOAUTO`; sysconfig capability bits `SYSC_HAS_*`.
- Dependencies: Linux list/spinlock/ioport types plus external `sysc_regbits`, clockdomain, clk, and DT-facing declarations. Header also exposes SoC init entrypoints such as `omap2420_hwmod_init()` and `omap3xxx_hwmod_init()`.
- Integration role: all static platform data files populate these structures; `omap_hwmod.c` consumes them to drive reset, idle, clock, and mapping logic.
- Risks: the API surface mixes policy flags, hardware capability flags, and core-internal flags in one structure set, so incorrect flag combinations can silently alter lifecycle behavior. Some comments explicitly mark fields/mechanisms as deprecated or temporary (`parent_hwmod`, setup-time flags).
- Study notes: `idlemodes` pack master/slave policies into one byte using `MASTER_STANDBY_SHIFT` and `SLAVE_IDLE_SHIFT`; OMAP2/3 and OMAP4 PRCM data are split into separate union members, which is why `soc_ops` in the C file is necessary.
