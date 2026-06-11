# Research: sources/bpf-next/drivers/power/supply/max77759_charger.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max77759_charger.c`
Purpose: modern MAX77759 charger driver as a platform child, exposing a USB `power_supply`, an OTG regulator, and notifier-driven coordination with another power-supply named `"tcpm-source"`. `struct max77759_charger` carries regmap, power-supply, regulator, delayed work, retry counters, IRQ numbers, and a protected `mode`; `charger_set_mode()` enforces allowed OFF→CHG/OTG transitions. Important configuration pieces are the `linear_range` tables for charge current, float voltage, and input current; initialization reads battery info, sets default or DT-derived charge targets, unlocks protected registers, disables wireless input/watchdog, and then services runtime current-limit updates through `psy_work_item()`. Integration is richer than older drivers: platform IRQ resources are named per event, the driver registers a power-supply notifier, and it publishes an OTG regulator with mode switching through charger registers.

Risks/study notes: `get_property()` writes `pval->intval = ret` for both values and errors, so callers must rely on the return code; that is conventional here but easy to misread. The asynchronous dependency on a specific external power-supply name (`"tcpm-source"`) is an implicit coupling point and the main behavior to study when tracing charging policy.
