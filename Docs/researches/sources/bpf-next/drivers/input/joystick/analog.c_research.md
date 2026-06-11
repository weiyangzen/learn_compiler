# Research: sources/bpf-next/drivers/input/joystick/analog.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/analog.c`
- Purpose: general analog joystick/gamepad driver for legacy gameports, supporting many feature combinations, cooked/raw reads, hats, and vendor-specific extensions.
- Important symbols/config: module param `map` populates `analog_options[]`; large bitmask feature model (`ANALOG_*`) drives axis/button/hats behavior; `analog_init_masks()` derives two logical devices from one port; `analog_parse_options()` accepts named presets like `auto`, `gamepad8`, `fullchf`.
- Dependencies/integration: uses `gameport` raw/cooked modes, polling, timing calibration (`analog_calibrate_timer()`), and input device registration per logical stick.
- Risks/study notes: many heuristics and `FIXME` comments, including use of `analog_options[0]` for all ports; protocol detection/calibration is timing-based and fragile; mask rewriting logic is dense and worth tracing carefully before modification.
