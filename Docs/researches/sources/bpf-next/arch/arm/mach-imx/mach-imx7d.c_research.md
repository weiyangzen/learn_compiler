# Research: sources/bpf-next/arch/arm/mach-imx/mach-imx7d.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mach-imx7d.c`
- Purpose: DT machine descriptor for i.MX7D/i.MX7S Cortex-A7 side, with ENET PHY clocking/setup and optional cpufreq-dt registration.
- Important symbols: `bcm54220_phy_fixup()`, `imx7d_enet_clk_sel()`, `imx7d_init_irq()/machine()/late()`, `imx7d_dt_compat`, SMP via `imx7_smp_ops`.
- Dependencies/integration/risk: much slimmer than i.MX6; notable because it sets no `of_platform_default_populate()` here, so device population may be handled elsewhere in this platform stack.
