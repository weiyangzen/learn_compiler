# Research: sources/bpf-next/arch/arm/mach-imx/mxc.h

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mxc.h`
- Common i.MX helper header. It exposes CPU-type predicates like `cpu_is_imx6sl()` / `cpu_is_imx6q()`, declares `tzic_enable_wake()` and `get_cpu_op`, defines `IMX_DDR_TYPE_LPDDR2`, and aliases relaxed MMIO helpers as `imx_readl/writel`.
- Dependencies are `soc/imx/cpu.h`, the global `__mxc_cpu_type`, and config gating such as `CONFIG_SOC_IMX6SL`. Study note: many PM paths depend on these helpers for SoC-specific register programming.
