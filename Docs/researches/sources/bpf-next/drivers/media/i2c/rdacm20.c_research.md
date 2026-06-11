# Research: sources/bpf-next/drivers/media/i2c/rdacm20.c

Source group: `group-002148-39a21325b196`
Grouped report: `Docs/researches/groups/group-002148-39a21325b196_research.md`

## `sources/bpf-next/drivers/media/i2c/rdacm20.c`
- Purpose: fixed-function driver for the IMI RDACM20 GMSL module, which combines a MAX9271 serializer and an OV10635 sensor. It exposes the module as a V4L2 camera subdevice with one hardcoded UYVY mode.
- Important symbols/configuration: `struct rdacm20_device` holds the serializer, a dummy I2C client for the sensor behind the serializer, and two runtime I2C addresses read from the `reg` property. Video parameters are fixed at 1280x800, `MEDIA_BUS_FMT_UYVY8_1X16`, and 44 MHz pixel rate. The enormous `ov10635_regs_wizard[]` table is the sensor/ISP configuration.
- Dependencies: `max9271.h` serializer helpers, plain I2C for the remote sensor, V4L2 subdev/media entity APIs, and device properties. There is no DT mode negotiation, no runtime PM, and almost no dynamic control surface.
- Integration role: `rdacm20_initialize()` configures the serializer, holds the sensor in reset over GMSL GPIO, reassigns serializer and sensor I2C addresses, verifies OV10635 ID, writes the full init table, and raises reverse-channel threshold. `s_stream` only toggles the serializer serial link.
- Risks: the driver is almost entirely hardcoded. The “wizard” table is undocumented and difficult to maintain. Streaming control does not program the sensor; it assumes the module is already configured to output valid video once the serial link is enabled. Address remapping and remote GPIO reset sequencing are critical and firmware-dependent.
- Study notes: treat this as a board/module driver rather than a reusable sensor driver. The real integration boundary is GMSL link bring-up plus remote SCCB reachability, not mode control.
