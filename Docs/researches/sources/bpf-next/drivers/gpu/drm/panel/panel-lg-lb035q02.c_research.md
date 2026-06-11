# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-lg-lb035q02.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lg-lb035q02.c`
- Purpose: SPI-controlled DRM panel driver for the LG.Philips LB035Q02 DPI LCD.
- Important symbols: `lb035q02_write()` builds the 3-byte register-index transfer and 3-byte value transfer in one SPI message; `lb035q02_init()` replays a datasheet-derived register table at probe time.
- Configuration/integration: this is a `spi_driver`, not DSI; runtime panel control is just an `"enable"` GPIO, while display timing is fixed at 320x240 with explicit bus flags for DE/sampling polarity.
- Runtime flow: `probe()` allocates the panel, fetches the enable GPIO, runs full panel initialization immediately, then registers the DRM panel; `enable()` / `disable()` only toggle the GPIO.
- Risks: initialization happens only once at probe, so any panel state loss outside probe/remove paths depends on system-level behavior; the comment in `get_modes()` documents contradictory clock-edge expectations between datasheet and observed hardware.
- Study notes: this is a good contrast case showing a DPI panel whose control plane is SPI-only and whose pixel stream is not managed through the same bus abstraction.
