# Research: sources/bpf-next/drivers/video/fbdev/core/fb_ddc.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fb_ddc.c`
Purpose: helper to read one EDID block over DDC using a bit-banged I2C adapter. Important symbols/config: `fb_ddc_read()`, internal `fb_do_probe_ddc_edid()`, `DDC_ADDR`, and retry logic with explicit SDA/SCL toggling and delays. Dependencies/integration: depends on `i2c-algo-bit`, `../edid.h`, and an adapter whose `algo_data` exposes raw line operations. Risks: timing is conservative and hardware-specific, only the base EDID block is read, and line release behavior is crucial because some displays power down if DDC lines remain asserted. Study notes: this is a helper, not a full EDID parser or connector framework.
