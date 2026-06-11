# Research: sources/bpf-next/drivers/input/touchscreen.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/touchscreen.c`
- Purpose: generic property parser and coordinate transformation helpers for touchscreen drivers.
- Important symbols/config: `touchscreen_parse_properties()` reads firmware properties like `touchscreen-min-x`, `touchscreen-size-x`, fuzz, max-pressure, `touchscreen-inverted-*`, and `touchscreen-swapped-x-y`; reporting helpers are `touchscreen_set_mt_pos()` and `touchscreen_report_pos()`.
- Dependencies/integration: uses generic device property APIs and input absinfo state; designed for both single-touch and multitouch by switching between `ABS_X/Y` and `ABS_MT_POSITION_X/Y`.
- Risks/study notes: inversion rewrites absinfo min/max to a zero-based range before later coordinate transforms; warnings are emitted if properties reference axes not enabled on the device; callers needing transformed coordinates without immediate reporting should preserve/use `struct touchscreen_properties`.
