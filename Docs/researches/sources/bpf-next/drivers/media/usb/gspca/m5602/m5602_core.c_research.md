# Research: sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_core.c

Source group: `group-002257-da1928088e36`
Grouped report: `Docs/researches/groups/group-002257-da1928088e36_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_core.c`
- Purpose: central ALi `m5602` bridge driver for gspca; owns USB IDs, bridge/sensor I2C transport, sensor probing order, stream start/stop hooks, and packet framing.
- Important symbols/config: module params `force_sensor`, `dump_bridge`, `dump_sensor`; USB ID table for `0402:5602`; `sensor_urb_skeleton` / `bridge_urb_skeleton`; `m5602_read_bridge()`, `m5602_write_bridge()`, `m5602_read_sensor()`, `m5602_write_sensor()`, `m5602_probe_sensor()`, `sd_desc`.
- Dependencies/integration: depends on gspca core, USB control transfers, and per-sensor descriptors from the included sensor headers. This is the shared transport layer every sensor backend uses.
- Risks: `m5602_wait_for_i2c()` busy-waits with no explicit timeout beyond read errors; 1-byte sensor reads have a visible `FIXME` for `po1030`; `m5602_dump_bridge()` is explicitly destructive until power-cycle; `m5602_start_transfer()` calls `sd->sensor->start(sd)` without checking its return value.
- Study notes: the frame parser expects headers like `ff xx xx xx ff ff`; sensor probing order is fixed and determines which backend wins on ambiguous hardware.
