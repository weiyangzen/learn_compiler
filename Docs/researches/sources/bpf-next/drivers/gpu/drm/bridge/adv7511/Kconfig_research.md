# Research: sources/bpf-next/drivers/gpu/drm/bridge/adv7511/Kconfig

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/Kconfig`
- Purpose: Kconfig for Analog Devices ADV7511-family bridge, optional audio, and optional CEC support.
- Important symbols/configuration: `CONFIG_DRM_I2C_ADV7511` selects DRM HDMI/bridge helpers and MIPI DSI; `CONFIG_DRM_I2C_ADV7511_AUDIO` depends on `SND_SOC`; `CONFIG_DRM_I2C_ADV7511_CEC` defaults `y`.
- Dependencies: `OF`, `REGMAP_I2C`, DRM helper stacks, and optionally sound/CEC helper infrastructure.
- Integration role: controls which companion source files are built into the ADV7511 driver object.
- Risks: audio and CEC compile-time stubs materially change bridge ops surface; DSI selection is unconditional under the main symbol because ADV7533/7535 live in the same driver family.
- Study notes: audio and CEC are split out but wired back into the main bridge through conditional function pointers.
