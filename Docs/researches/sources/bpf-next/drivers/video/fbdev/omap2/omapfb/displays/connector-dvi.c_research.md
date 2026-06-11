# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/connector-dvi.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/connector-dvi.c`
Purpose: generic DVI connector sink for the omap2 DSS stack, with optional DDC/EDID reading over an I2C adapter described in DT.

Important symbols/configuration: `dvic_default_timings` are VGA-like; `dvic_ddc_read()` performs repeated-start DDC transactions with retries; `dvic_read_edid()` reads one or two EDID blocks depending on extension count; `dvic_detect()` uses DDC readability as presence detection.

Dependencies/integration role: proxies enable/timing ops to an upstream DVI-capable DSS device (`in->ops.dvi`), gets source device from OF graph, and optionally acquires `ddc-i2c-bus` from DT.

Risks: detection via DDC read can misclassify passive/no-DDC setups; if no I2C adapter exists, detect returns true and EDID read returns `-ENODEV`; only up to two EDID blocks are read.

Study notes: good example of connector logic distinct from encoder logic; compare with `connector-hdmi.c`, which delegates EDID down to HDMI transport.
