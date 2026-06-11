# Research: sources/bpf-next/drivers/gpu/drm/bridge/ti-tfp410.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/ti-tfp410.c`
- Purpose: DRM bridge/connector driver for TI TFP410 DVI transmitter, supporting both platform and I2C instantiation, downstream EDID/HPD delegation, bus-format/timing configuration, and optional powerdown GPIO.
- Important symbols/config: `struct tfp410` embeds both `drm_bridge` and `drm_connector`; `tfp410_attach()` creates a connector unless `NO_CONNECTOR`, enables downstream HPD callback with debounce work, and propagates DDC; `tfp410_parse_timings()` derives bus flags/format from DT (`pclk-sample`, `bus-width`, `ti,deskew`) or defaults in I2C mode; `tfp410_mode_valid()` enforces 25-165 MHz.
- Dependencies/integration/risk/study notes: relies on DRM connector helpers, downstream bridge ops, DT graph, GPIO, delayed work; integration role is a bridge that can terminate the chain with its own connector instead of using bridge_connector helper; risks are that I2C mode does not actually program chip timings, fallback no-EDID modes are generic only, and dual registration paths require matching teardown discipline.
