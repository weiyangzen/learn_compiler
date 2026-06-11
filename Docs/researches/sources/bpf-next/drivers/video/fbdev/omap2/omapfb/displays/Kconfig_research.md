# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/Kconfig

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/Kconfig`
Purpose: Kconfig menu for omap2 DSS panel, connector, and encoder drivers.

Important symbols/configuration: tristate entries for analog/DVI/HDMI connectors, several panel drivers, and encoder chips; many depend on `SPI`, `I2C`, or `BACKLIGHT_CLASS_DEVICE`; several disable themselves when corresponding DRM panel/bridge drivers are enabled.

Dependencies/integration role: drives which display-side modules in `displays/Makefile` are built.

Risks: coexistence guards with DRM are per-driver and may diverge over time; help text documents intended hardware pairings.

Study notes: this menu makes the omap2 fbdev display layer look much closer to the later DRM component split: panel, connector, bridge/amplifier, transport.
