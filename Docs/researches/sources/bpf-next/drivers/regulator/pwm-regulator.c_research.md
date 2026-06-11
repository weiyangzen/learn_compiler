# Research: sources/bpf-next/drivers/regulator/pwm-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/pwm-regulator.c`
- Purpose: generic platform driver exposing a regulator implemented by a PWM output, supporting either discrete voltage tables or a continuous duty-cycle-to-voltage mapping.
- Important symbols: `struct pwm_regulator_data`, `pwm_regulator_init_table()`, `pwm_regulator_init_continuous()`, and two regulator-op sets (`voltage_table_ops` vs `voltage_continuous_ops`).
- Dependencies/integration: platform/OF only, PWM subsystem, optional enable GPIO, regulator core constraints from `of_get_regulator_init_data()`, compatible `pwm-regulator`.
- Configuration behavior: DT may provide `voltage-table` for selector-based mode or `pwm-dutycycle-range` plus `pwm-dutycycle-unit` for continuous mode; boot-on handling preserves output voltage before regulator core enables the PWM.
- Risks: continuous mode depends on regulator constraints `min_uV`/`max_uV`; bad or missing constraints could make the voltage math invalid. `of_get_regulator_init_data()` failure is returned as `-ENOMEM`, which is semantically imprecise.
- Study notes: the code carefully handles inverted polarity in continuous mode and preserves duty cycle when the PWM is disabled.
