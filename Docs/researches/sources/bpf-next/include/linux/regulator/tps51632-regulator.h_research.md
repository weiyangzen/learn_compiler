# Research: sources/bpf-next/include/linux/regulator/tps51632-regulator.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/regulator/tps51632-regulator.h`
Purpose: platform-data contract for the TPS51632 regulator driver. The only exported symbol is `struct tps51632_regulator_platform_data`, which carries regulator init data plus PWM-DVFS configuration (`enable_pwm_dvfs`, `dvfs_step_20mV`, `max_voltage_uV`, `base_voltage_uV`). Integration role is legacy board/platform setup rather than runtime driver logic. Risk: no validation is visible here, so inconsistent voltage/base-step combinations would have to be caught in the driver.
