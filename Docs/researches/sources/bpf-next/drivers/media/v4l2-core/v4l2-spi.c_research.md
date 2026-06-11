# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-spi.c

Source group: `group-002273-df6befc6695c`
Grouped report: `Docs/researches/groups/group-002273-df6befc6695c_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-spi.c`
Purpose: helper routines to bind V4L2 subdevices to SPI devices.

Important symbols/configuration:
- `v4l2_spi_subdev_init()` initializes `struct v4l2_subdev` from `struct spi_device`, sets `V4L2_SUBDEV_FL_IS_SPI`, owner/dev pointers, cross-links drvdata, and names the subdev.
- `v4l2_spi_subdev_unregister()` unregisters dynamically-created SPI devices only when they are not firmware-described (`!of_node && !fwnode`).
- `v4l2_spi_new_subdev()` creates an SPI child from `spi_board_info`, optionally loads module by `modalias`, grabs module ref, retrieves the subdev from SPI drvdata, and registers it with a `v4l2_device`.

Dependencies/integration:
- Depends on SPI core device creation and V4L2 device/subdev registration internals (`__v4l2_device_register_subdev`).
- Intended for board-info style or dynamically instantiated SPI-attached sensors/bridges.

Risks:
- Assumes the SPI driver's probe has already set `spi_set_drvdata(spi, sd)` before `v4l2_spi_new_subdev()` reads it.
- Cleanup paths depend on correct module refcount symmetry and unregistering the SPI device if subdev registration fails.

Study notes:
- This is small but important legacy glue between bus enumeration and V4L2 subdev registration.
