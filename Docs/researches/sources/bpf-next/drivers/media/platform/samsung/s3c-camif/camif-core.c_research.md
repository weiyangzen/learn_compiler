# Research: sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-core.c

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-core.c`
- Purpose: device-level bring-up/teardown for CAMIF: format lookup, scaler factor calculation, clocks, sensor registration, media graph construction, IRQ registration, probe/remove, runtime PM, and SoC variant tables.
- Important symbols: `camif_formats[]`, `s3c_camif_find_format`, `s3c_camif_get_scaler_config`, `camif_register_sensor`, `camif_create_media_links`, `s3c_camif_probe/remove`, `s3c244x_camif_variant`, `s3c6410_camif_variant`.
- Dependencies/integration: binds platform data (`gpio_get/gpio_put`, sensor I2C info), instantiates the sensor subdev, registers the internal CAMIF subdev and both video nodes, and wires them into a media-device topology.
- Risks/study notes: `camif_register_sensor()` tolerates `get_fmt` failure and leaves initial synchronization best-effort until later pipeline validation. Clock acquisition/preparation is manual rather than devm-managed. Variant tables drive most behavior limits; understanding `vp_pix_limits`, `pix_limits`, and `ip_revision` is key before changing scaling/crop logic.
