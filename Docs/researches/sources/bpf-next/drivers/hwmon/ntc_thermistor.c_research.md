# Research: sources/bpf-next/drivers/hwmon/ntc_thermistor.c

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/ntc_thermistor.c`
- Purpose: generic platform hwmon driver for many NTC thermistor parts, converting ADC voltage readings into resistance and then into temperature using static compensation tables.
- Important symbols: large `ntc_compensation` tables define ohm-to-°C points; `struct ntc_data` stores divider configuration and an IIO voltage channel; `get_ohm_of_thermistor()`, `lookup_comp()`, and `get_temp_mc()` implement divider math, bounds checking, binary search, and interpolation.
- Configuration/dependencies: depends on an IIO voltage channel and device properties `pullup-uv`, `pullup-ohm`, `pulldown-ohm`, plus optional `connected-positive`; OF and platform IDs select which compensation table to use.
- Integration role: bridges IIO ADC consumers into the hwmon ABI, giving boards a reusable thermistor path without custom drivers. `HWMON_C_REGISTER_TZ` also signals thermal-zone registration support.
- Risks: fallback ADC scaling assumes 12-bit resolution if processed conversion is unavailable; out-of-range voltage/resistance returns `-ENODATA`, so bad divider configuration silently manifests as missing readings; compensation accuracy is table-limited and interpolation is linear between discrete points.
- Study notes: the core logic is reusable and self-contained; the property validation in probe is the critical setup contract for any board using this driver.
