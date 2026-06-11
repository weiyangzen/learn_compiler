# Research: sources/bpf-next/drivers/pmdomain/sunxi/sun55i-pck600.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/sunxi/sun55i-pck600.c`
Purpose: generic PM-domain driver for Allwinner blocks that look like Arm PCK-600 / PPU instances. Important symbols: `sunxi_pck600_desc` captures per-SoC domain names, delay register offsets, default delay values, and whether reset control is required; `sunxi_pck600_pd_set_power()` writes `PPU_PWPR` then polls `PPU_PWSR` until `PPU_PWR_STATUS` reaches `PPU_POWER_MODE_ON/OFF`. Dependencies/integration: each domain occupies a `PPU_REG_SIZE` stride, setup writes device/logic/off2on delays before `pm_genpd_init()`, and DT compatibles select A523 or A733 domain layouts. Risks/study notes: initial state is hardcoded as “on” in `pm_genpd_init(..., false)`, which may diverge from real hardware state; there is no provider removal path in this file.
