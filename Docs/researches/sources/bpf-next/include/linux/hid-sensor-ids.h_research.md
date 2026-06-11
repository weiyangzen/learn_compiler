# Research: sources/bpf-next/include/linux/hid-sensor-ids.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hid-sensor-ids.h`
- Purpose: exhaustive table of HID sensor usage IDs, units, and common property selectors used by sensor hub code and drivers.
- Important symbols: sensor collection/usages for accelerometer, ALS, proximity, pressure, temperature, humidity, gyro, orientation, time, unit encodings, common property IDs, batch mode/report state/power state enums, and custom sensor field macros.
- Dependencies/integration: pure macro header consumed by HID sensor parsing and IIO sensor drivers; pairs directly with `hid-sensor-hub.h`.
- Risks: correctness depends on exact numeric values from the HID sensor spec; typo risk is visible (`HID_USAGE_SENSOR_PROY_POWER_STATE`, `HID_USAGE_SENSOR_DATA_FIELE_TIME_SINCE_SYS_BOOT`) and should make readers cautious when grepping or adding new usages.
- Study notes: use this as a vocabulary map when reading sensor drivers; property selectors and data modifiers are especially important for matching report fields to configuration/state.
