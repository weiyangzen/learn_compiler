# Research: sources/bpf-next/drivers/power/supply/ab8500_chargalg.c

Source group: `group-003100-dde77b98c11f`
Grouped report: `Docs/researches/groups/group-003100-dde77b98c11f_research.md`

## `sources/bpf-next/drivers/power/supply/ab8500_chargalg.c`
- Purpose: central AB8500 charging state machine coordinating battery telemetry, charger health, temperature policy, safety timers, maintenance charging, and charger backend ops.
- Important symbols: `enum ab8500_chargalg_states` plus `states[]` names; `struct ab8500_chargalg` with charger/battery/event state, timers, and workqueues; `ab8500_chargalg_algorithm()`; backend control helpers `ab8500_chargalg_ac_en()`, `usb_en()`, `update_chg_curr()`, `stop_charging()`, `start_charging()`.
- Dependencies/configuration: depends on the power-supply graph, `ab8500-bm.h` defaults, `ab8500-chargalg.h` charger ops, hrtimers, workqueues, and component binding. It consumes properties from battery, AC, USB, and temperature-related PSUs by iterating all PSUs that list `"ab8500_chargalg"` in `supplied_to`.
- Integration role: this is the policy/orchestration layer for the AB8500 stack. It does not touch charger registers directly; instead it translates aggregated PSU state into charger ops and exported `STATUS/HEALTH`.
- Risks: the “charger current maximization” code in the visible file only reacts to bad conditions and resets current, but no visible path actually increases current above the original setpoint, so the maximization feature appears incomplete here. Behavior also depends heavily on PSU naming/type contracts and external `supplied_to` wiring.
- Study notes: the state machine order matters: charger presence and fatal conditions are checked before steady-state charging paths, then maintenance charging and restart logic sit on top of normal CC/CV charging.
