# Research: sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_sensor.h

Source group: `group-002257-da1928088e36`
Grouped report: `Docs/researches/groups/group-002257-da1928088e36_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_sensor.h`
- Purpose: common sensor abstraction layer for all m5602 sensor backends.
- Important symbols/config: private V4L2 control IDs for green balance and noise suppression; `enum sensors` matches the `force_sensor` module parameter values; `enum instruction` defines `BRIDGE`, `SENSOR`, `SENSOR_LONG`; `struct m5602_sensor` is the shared callback ABI.
- Dependencies/integration: includes `m5602_bridge.h`; every sensor header exports a static `struct m5602_sensor` instance conforming to this contract, and `m5602_core.c` uses it uniformly.
- Risks: no capability flags beyond `i2c_slave_id` and `i2c_regW`, so backend differences are encoded in ad hoc control logic and init tables.
- Study notes: understanding this struct is enough to see how sensor-specific files plug into the generic bridge/core flow.
