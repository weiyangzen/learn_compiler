# Research: sources/bpf-next/drivers/gpu/drm/gma500/cdv_device.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/cdv_device.c`
Purpose: Cedarview-specific chip-ops implementation covering output discovery, backlight math, power-management hooks, save/restore state, hotplug, and property creation. Important symbols: `cdv_output_init`, PWM/backlight helpers, sideband root-port accessors `CDV_MSG_READ32/WRITE32`, `cdv_init_pm`, `cdv_save_display_registers`/`restore`, hotplug work, property attachers, `cdv_regmap`, and exported `cdv_chip_ops`. Dependencies/integration: feeds the generic PSB/GMA framework through `struct psb_ops`; output init instantiates CRT/LVDS/HDMI/DP depending on register-detected presence. Risks/study notes: many magic register values/PCI config offsets are undocumented, suspend/resume still uses legacy connector `dpms` callbacks directly, and hotplug processing is deferred to workqueue then `drm_helper_hpd_irq_event()`.
