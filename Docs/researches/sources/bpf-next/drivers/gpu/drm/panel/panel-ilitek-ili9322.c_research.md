# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9322.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9322.c`
- Purpose: SPI/regmap-based DRM panel driver for ILI9322 controllers that can front several distinct input buses and internally scale some modes down to a 320x240 TFT.
- Important symbols: `struct ili9322_config` is the per-system ABI surface (panel size, signal polarities, input mode, voltage tuning, gamma arrays); `struct ili9322` stores computed register values; regmap bus hooks implement 8-bit register/value SPI transfers with bit 7 as read/write selector.
- Configuration/data: multiple predefined DRM modes correspond to serial RGB, parallel RGB, YUV, and BT.656 input modes. OF match includes a fully described `dlink,dir-685-panel` config and a generic `ilitek,ili9322` entry with `NULL` data.
- Dependencies: SPI, regmap, three regulators (`vcc`, `iovcc`, `vci`), optional reset GPIO, videomode/DRM panel core.
- Integration role: acts more like a bridge/configurator than a pure glass description: the exported connector mode reflects the incoming video stream the controller accepts, not necessarily the physical pixel matrix.
- Risks: visible bug in probe defaulting: when `vcom_amplitude_percent` is absent, the code writes `ili->vcom_high = U8_MAX` instead of `ili->vcom_amplitude = U8_MAX`. Generic `ilitek,ili9322` match has `NULL` config, but probe rejects missing configuration. Several validation/error messages have minor formatting/wording issues only.
- Study notes: good example of system-specific configuration baked into `of_match` data instead of panel-specific init blobs. Gamma is packed from separate positive/negative nybbles into eight hardware registers.
