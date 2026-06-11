# Research: sources/bpf-next/drivers/power/supply/ab8500_btemp.c

Source group: `group-003100-dde77b98c11f`
Grouped report: `Docs/researches/groups/group-003100-dde77b98c11f_research.md`

## `sources/bpf-next/drivers/power/supply/ab8500_btemp.c`
- Purpose: AB8500 battery temperature and battery-ID driver combining thermal-zone readings, BATCTRL resistance measurement, IRQ-derived thermal events, and a power-supply interface.
- Important symbols: `struct ab8500_btemp`, event/range structs, periodic worker `ab8500_btemp_periodic_work()`, BATCTRL resistance helpers, IRQ handlers for battery removal and thermal thresholds, and PSU `"ab8500_btemp"`.
- Dependencies/configuration: requires thermal zone `"battery-thermal"`, IIO channel `"bat_ctrl"`, ABX500 register access, and an FG provider reachable through `ab8500_fg_get()`. Uses the component framework to defer workqueue startup until binding.
- Integration role: exports battery-present/temp signals and tracks AC/USB external power changes to alter periodic measurement cadence; it also validates the battery pack via the BATCTRL identification resistor.
- Risks: `ab8500_btemp_get_temp()` initializes `temp = 0` and then compares that zero against threshold limits before possibly returning `di->bat_temp`, so the event-based clamping logic looks wrong. Probe adds the device to `ab8500_btemp_list`, but visible remove path does not `list_del()`. Battery-ID failure is only logged, so the driver may continue with an unknown pack.
- Study notes: this driver mixes two temperature paths: continuous thermal-zone polling for actual temperature and PMIC IRQ thresholds for coarse event classification/hysteresis.
