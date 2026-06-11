# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-raspberrypi-touchscreen.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raspberrypi-touchscreen.c`
- Purpose: Composite driver for the Raspberry Pi 7" touchscreen, combining an I2C-attached ATTINY88 power/PMU, a Toshiba TC358762 DSI-DPI bridge programmed through DSI generic writes, and a DRM panel abstraction.
- Important symbols/config: Large register block defines TC358762 internal registers; the I2C `REG_*` enum addresses the ATTINY MCU; a separate lightweight MIPI-DSI driver (`RPI_DSI_DRIVER_NAME`) is registered just to attach the virtual DSI device.
- Dependencies/integration: I2C side discovers/creates a DSI child via OF graph, then panel prepare/enable use both I2C writes (power, PWM, orientation) and DSI generic bridge register writes. Mode is a single 800x480 timing derived from Pi firmware.
- Risks: `rpi_touchscreen_write()` ignores the return value from `mipi_dsi_generic_write()`, so bridge programming failures are silent. Probe sequencing depends heavily on OF graph correctness and dual-driver registration order.
- Study notes: This is atypical among panel drivers because it is a bridge/power-controller orchestrator, not just a panel IC driver. `prepare()` powers the ATTINY-controlled rails first, then initializes the DSI/PPI/LCD blocks inside the Toshiba bridge.
