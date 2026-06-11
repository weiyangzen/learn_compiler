# Research: sources/bpf-next/drivers/power/supply/max8925_power.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max8925_power.c`
Purpose: older combined power driver for MAX8925 exposing three separate supplies (`ac`, `usb`, `battery`) and directly managing charger enable/disable and ADC measurements through PMIC I2C subfunctions. `struct max8925_power_info` stores online flags, charger mode config, platform callbacks, and policy bits like `batt_detect`, `topoff_threshold`, `fast_charge`, `no_temp_support`, and `no_insert_detect`; IRQ-driven charger events are handled in `max8925_charger_handler()`. Measurement flow is synchronous and primitive: `start_measure()` kicks an ADC command and immediately reads two result bytes for voltage/current properties. Integration is with the MAX8925 MFD, platform data or DT child node `"charger"`, raw IRQ allocation, and multiple `power_supply_desc`s.

Risks/study notes: `max8925_init_charger()` ignores the return value from most `REQUEST_IRQ()` calls and probe ignores the function’s return entirely, so partial IRQ setup failures may be silent. ADC conversion flow has no explicit conversion delay or completion check in the visible code, so measurement validity depends on PMIC behavior not shown here.
