# Research: sources/bpf-next/arch/arm/mach-imx/pm-imx7ulp.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/pm-imx7ulp.c`
- Simple i.MX7ULP low-power-mode programming around `SMC_PMCTRL`. `imx7ulp_set_lpm()` selects run/wait/stop encodings and `imx7ulp_pm_init()` maps the SMC1 block and forces run mode initially.
- Dependencies are DT compatible `"fsl,imx7ulp-smc1"` and `enum ulp_cpu_pwr_mode` from shared headers. Study note: there is no suspend framework registration here, only low-level mode selection.
