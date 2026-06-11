# Research: sources/bpf-next/drivers/leds/flash/leds-ktd2692.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-ktd2692.c`
- Purpose: ExpressWire-based flash/torch driver for Kinetic KTD2692 using a control GPIO plus optional auxiliary enable GPIO and regulator.
- Important symbols/configuration: `struct ktd2692_context` embeds `expresswire_common_props`, a `led_classdev_flash`, mutex, regulator, aux GPIO, and cached mode. `ktd2692_timing` defines the pulse timings consumed by `expresswire_write_u8()`. Mode registers are synthesized by OR-ing command bases such as `KTD2692_REG_MOVIE_CURRENT_BASE` and `KTD2692_REG_MODE_BASE`.
- Dependencies/integration: DT-compatible `"kinetic,ktd2692"`; depends on the shared ExpressWire helper API (`MODULE_IMPORT_NS("EXPRESSWIRE")`). Child DT supplies current/timeout limits; driver registers only a flash-class LED, no V4L2 device.
- Risks/study notes: flash timeout programming happens only in `strobe_set`; `timeout_set()` is intentionally a no-op because the framework caches the value. Like several simple flash drivers, the strobe path forces the class brightness back to off afterward. The driver assumes a single child LED node and stores the LED name directly from DT label/name.
