# Research: sources/bpf-next/drivers/hwmon/occ/common.c

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/occ/common.c`
- Purpose: core OCC polling, response parsing, dynamic hwmon attribute creation, and common activation/lifecycle logic shared by POWER8 and POWER9+ transports.
- Important symbols: `struct temp_sensor_*`, `freq_sensor_*`, `power_sensor_*`, `caps_sensor_*`, and `extended_sensor` describe multiple OCC sensor-format versions; `occ_poll()` sends the standard poll command and tracks communication/safe-state errors; `occ_setup_sensor_attrs()` dynamically creates sysfs attributes based on parsed blocks and versions.
- Configuration/dependencies: relies on transport-supplied `occ->send_cmd`, `powr_sample_time_us`, and `poll_cmd_data`; uses hwmon sysfs attribute helpers rather than `hwmon_ops`; `occ_parse_poll_response()` discovers sensor blocks by four-character eyecatchers like `TEMP`, `POWR`, `CAPS`, `EXTN`.
- Integration role: this file is the ABI heart of OCC support. It hides transport details and turns a versioned OCC binary response into stable hwmon files such as `tempX_input`, `powerX_average`, capability caps, and extended sensor views.
- Risks: sensor ABI is dynamically synthesized, so OCC format/version changes directly affect which files appear; many code paths interpret packed big-endian structures with version-specific semantics, which is error-prone; power-cap write support (`occ_set_user_power_cap`) assumes a specific command contract.
- Study notes: read this together with `common.h` and `sysfs.c`. The dynamic attribute builder is the main complexity, especially the special handling for power format `0xA0`.
