# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsiphy.c

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispcsiphy.c`
- Purpose: programs CSI PHY routing, power, timing, lane mapping, and acquisition/release lifecycle shared by CSI2 and CCP2 frontends.
- Important symbols/config: `csiphy_routing_cfg_3630()`, `csiphy_routing_cfg_3430()`, `csiphy_set_power()`, `omap3isp_csiphy_config()`, `omap3isp_csiphy_acquire()`, `omap3isp_csiphy_release()`, `omap3isp_csiphy_init()`. Timing constants `TCLK_TERM`, `TCLK_MISS`, `TCLK_SETTLE` and computed THS/TCLK fields drive PHY setup.
- Dependencies: uses `regmap` to reach SoC control/syscon routing registers, regulator API for PHY power, `ispreg.h` PHY/MMIO definitions, bus configuration from `v4l2_subdev_to_bus_cfg()`, and CSI2 reset via `omap3isp_csi2_reset()`.
- Integration role: acts as the shared ownership/serialization layer for physical camera lanes. `acquire()` enables regulator, resets receiver, binds the owning media entity, configures routing/timing/lane positions, then powers/autoswitches PHY on OMAP3630.
- Risks: routing config for 3630 is only applied on power-on path (`on == true`), whereas 3430 explicitly clears routing on release; comments explain power-domain behavior, but asymmetry is worth noting. `omap3isp_csiphy_release()` exits early on missing buscfg after lock acquisition, leaving regulator/power unchanged. Lane validation is strict but only based on visible buscfg data.
- Study notes: DDR clock estimate derives from `external_rate`, lane count, and bus width; that feeds TRM-based settle/term formulas. CCP2 and CSI2 share the same lane configuration structure path, selected from `buscfg->interface`.
