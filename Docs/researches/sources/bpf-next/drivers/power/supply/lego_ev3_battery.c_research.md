# Research: sources/bpf-next/drivers/power/supply/lego_ev3_battery.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/lego_ev3_battery.c`
- Purpose: battery telemetry driver for LEGO MINDSTORMS EV3, combining IIO voltage/current sensing with a GPIO-based rechargeable-pack selector.
- Important symbols/config: `lego_ev3_battery_get_property()` derives battery voltage from measured divider voltage plus transistor and shunt-drop corrections, exposes current, design limits, technology, and `SYSTEM` scope; `set_property()` allows a one-way override from unknown chemistry to `NiMH`.
- Dependencies/integration: depends on IIO `"voltage"` and `"current"` channels plus a `"rechargeable"` GPIO; DT match is `"lego,ev3-battery"`; registers one `"lego-ev3-battery"` supply.
- Risks/study notes: `v_max`/`v_min` values for Li-ion and alkaline packs are stored as `84000000`, `60000000`, `90000000`, etc., which are 10x larger than the comments imply if interpreted as microvolts; writable chemistry override is intentionally irreversible until reboot/reprobe.
