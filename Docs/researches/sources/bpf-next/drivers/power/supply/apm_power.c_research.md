# Research: sources/bpf-next/drivers/power/supply/apm_power.c

Source group: `group-003101-38d7c5a3e186`
Grouped report: `Docs/researches/groups/group-003101-38d7c5a3e186_research.md`

## `sources/bpf-next/drivers/power/supply/apm_power.c`
Purpose: Legacy APM-emulation bridge that derives `apm_power_info` from the modern power-supply class by selecting a “main battery” and synthesizing APM-style line status, battery status, battery life, and remaining time.

Important symbols/configuration:
- Global state: `main_battery` guarded by `apm_mutex`.
- Battery selection:
  - `find_main_battery()` iterates all power supplies via `power_supply_for_each_psy()`.
  - Prefers batteries with `desc->use_for_apm`, otherwise chooses the largest by charge or energy capacity.
- Estimation helpers:
  - `calculate_capacity()` tries energy, then charge, then voltage based percentages.
  - `calculate_time()` / `do_calculate_time()` estimate minutes to full/empty from current and full/empty/now properties.
- `apm_battery_apm_get_power_status()` is the exported APM callback: maps power-supply properties into `struct apm_power_info` fields.

Dependencies:
- Power-supply core properties across batteries.
- APM emulation hook `apm_get_power_status` from `linux/apm-emulation.h`.

Integration role:
- Kernel compatibility shim for old APM userspace expectations on top of the generic power-supply subsystem.
- It does not register a power supply; it installs a global callback during module init.

Risks:
- Heuristic battery selection can be wrong on multi-battery systems, especially when charge- and energy-based maxima disagree.
- Time/capacity calculations assume property consistency and can produce rough estimates when only voltage-backed data exists.
- Global singleton design means one chosen battery drives all APM output.

Study notes:
- This is infrastructure glue, not hardware control.
- The file is valuable mainly for understanding how the power-supply class can be reduced to legacy abstractions and which properties are considered interchangeable fallbacks.
