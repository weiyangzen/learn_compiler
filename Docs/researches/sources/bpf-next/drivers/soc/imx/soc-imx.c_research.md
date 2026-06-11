# Research: sources/bpf-next/drivers/soc/imx/soc-imx.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/imx/soc-imx.c`
- Purpose: generic older i.MX/Vybrid SoC registration path that creates a `soc_device` with family/model/revision/UID.
- Important symbols/config: `imx_soc_device_init()` runs at `device_initcall`; big switch over `__mxc_cpu_type`; UID extraction paths for IIM, OCOTP, and ULP variants; uses `imx_get_soc_revision()`.
- Dependencies/integration: depends on architecture globals from `soc/imx/cpu.h`, DT root `model`, and syscon regmaps for fuse blocks.
- Risks/study notes: error handling is manual rather than devm-based because this is early init code, and failures after registration do not unregister because registration is terminal-success only. The file only covers CPUs represented in the switch; unknown types fall back to `"Unknown"`.
