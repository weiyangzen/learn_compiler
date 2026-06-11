# Research: sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_pb0100.h

Source group: `group-002261-0bf894ef8fa8`
Grouped report: `Docs/researches/groups/group-002261-0bf894ef8fa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_pb0100.h`
- Purpose: PB0100 register map, mode flags, function declarations, and backend descriptor.
- Important symbols: `PB_*` sensor register definitions, `PB0100_CROP_TO_VGA` / `PB0100_SUBSAMPLE` mode flags, and `stv06xx_sensor_pb0100` with packet-size bounds.
- Dependencies/integration: used by the PB0100 backend and the STV06XX core through the sensor descriptor.
- Risks: like other STV06XX sensor headers, it defines objects directly; packet size assumptions are hardcoded.
- Study notes: the header makes clear that PB0100 uses 16-bit I2C words (`i2c_len = 2`) unlike VV6410/HDCS.
