# Research: sources/bpf-next/drivers/hwmon/smpro-hwmon.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/smpro-hwmon.c`
- Purpose: hwmon frontend for Ampere SMPro logical power/thermal telemetry, exposing multiple temperature, voltage, current, and power channels with labels.
- Important symbols: Static `temperature[]`, `voltage[]`, `curr_sensor[]`, and `power[]` tables define register maps and labels; `smpro_read_*()` functions apply per-class scaling such as signed temperatures and split watt/milliwatt power registers.
- Dependencies/integration: Platform child consumes a parent `regmap` and registers a multi-channel hwmon device with `read`, `read_string`, and `is_visible`; temp visibility is runtime-filtered by probing for invalid `0xFFFF` register values.
- Risks/study notes: Only temperature visibility is dynamically suppressed; voltage/current/power channels are assumed to exist if declared; signed temperature decoding via `sign_extend32(value, 8)` is worth verifying against hardware bit width expectations.
