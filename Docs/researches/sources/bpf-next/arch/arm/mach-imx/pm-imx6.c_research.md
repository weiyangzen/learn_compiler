# Research: sources/bpf-next/arch/arm/mach-imx/pm-imx6.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/pm-imx6.c`
- Full i.MX6 PM stack for standby and suspend-to-RAM across multiple SoC variants. It defines per-SoC `imx6_pm_socdata`, prepares OCRAM-resident suspend code and `struct imx6_cpu_pm_info`, programs CCM low-power mode in `imx6_set_lpm()`, manages RBC and well-bias settings, and installs suspend ops.
- Dependencies: DT compatibles for MMDC/SRC/IOMUXC/GPC/PL310, `imx_mmdc_get_ddr_type()`, GPC/anatop helpers, syscon/regmap, and low-level `imx6_suspend` assembly. Risks/study notes: the `imx6_cpu_pm_info` layout is tightly coupled to `suspend-imx6.S`; the visible code embeds erratum workaround `ERR007265`; SoC selection depends on CPU-type helpers and exact DT compatible strings.
