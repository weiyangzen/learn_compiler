# Research: sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7511_drv.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7511_drv.c`
- Purpose: main ADV7511-family DRM bridge driver covering probe/remove, regmap setup, power sequencing, IRQ/HPD/DDC handling, EDID fetch, mode/config programming, HDMI infoframe plumbing, and bridge registration.
- Important symbols: `adv7511_power_on/off()`, `adv7511_irq_process()`, `adv7511_get_edid_block()`, `adv7511_mode_set()`, `adv7511_set_link_config()`, and `adv7511_bridge_funcs`; chip variant tables `adv7511_chip_info`, `adv7533_chip_info`, `adv7535_chip_info`.
- Dependencies: I2C ancillary devices for EDID/packet/CEC spaces, regulators/GPIO, DRM bridge+EDID+HDMI helpers, optional MIPI DSI/audio/CEC support.
- Integration role: family hub that binds variant quirks and optional modules into one DRM bridge implementation.
- Risks: unplug resets the chip, so the driver relies on regcache dirty/sync and HPD heuristics to rebuild state; EDID reads temporarily power the chip even when the output is nominally off; multiple ancillary I2C devices mean probe/remove ordering matters.
- Study notes: `bridge.ops` is assembled dynamically based on compiled features and IRQ availability; ADV7533/7535 are treated as DSI-fed members of the same family.
