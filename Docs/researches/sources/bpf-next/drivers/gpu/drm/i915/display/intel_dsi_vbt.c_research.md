# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_vbt.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_vbt.c`
Parses and executes VBT MIPI sequence elements for DSI panels, plus VBT-derived DSI parameter initialization and optional GPIO setup hacks for BYT/CHV. Important machinery includes sequence element executors (`SEND_PKT`, `DELAY`, `GPIO`, `I2C`, `SPI`, `PMIC`), `intel_dsi_vbt_exec_sequence()`, `intel_dsi_vbt_init()`, and `intel_dsi_vbt_gpio_init()`; it bridges static BIOS/VBT data into runtime panel bring-up behavior. Risks are significant: sequence parsing depends on versioned binary layouts, some operations are unsupported or skipped, GPIO handling contains platform-specific hacks, and several paths assume side effects from partially registered MIPI devices.
