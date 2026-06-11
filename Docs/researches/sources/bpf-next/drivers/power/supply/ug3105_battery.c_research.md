# Research: sources/bpf-next/drivers/power/supply/ug3105_battery.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/ug3105_battery.c`
- Purpose/integration: uG3105 battery monitor driver built around `adc-battery-helper`; it starts the chip, converts raw voltage/current registers using sense-resistor-derived scale factors, and delegates most property handling to helper callbacks.
- Key points/risks: visible functionality intentionally ignores the coulomb counter and instead reports only ADC-based instantaneous voltage/current through `ug3105_get_voltage_and_current_now()`. PM hooks stop/start the chip around helper suspend/resume; scaling depends on optional `upisemi,rsns-microohm`, so wrong board data directly skews current reporting.
