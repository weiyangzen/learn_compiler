# Research: sources/bpf-next/drivers/thermal/intel/intel_bxt_pmic_thermal.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_bxt_pmic_thermal.c`
Maps Broxton PMIC thermal IRQ bits to named thermal zones (`STR0`..`STR3`) and refreshes those zones when PMIC registers indicate trip activity. The design is table-driven through `trip_config_map`, `thermal_irq_map`, and `pmic_thermal_data`, with dependencies on the Intel SoC PMIC regmap/IRQ framework and the thermal core; study the interrupt handler’s register-walk logic and hardcoded thermal-zone name lookup because the event-status read is only used to trigger updates, not to differentiate trip direction.
