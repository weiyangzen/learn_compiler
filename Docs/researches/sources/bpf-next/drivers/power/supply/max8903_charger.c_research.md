# Research: sources/bpf-next/drivers/power/supply/max8903_charger.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max8903_charger.c`
Purpose: GPIO-driven platform charger driver for the MAX8903, representing charger presence/status/fault without any register bus. `struct max8903_data` tracks optional GPIOs (`dok`, `uok`, `chg`, `flt`, `dcm`, `usus`) and mandatory-enough enable path (`cen` with at least one input source), then exposes a single power-supply whose `type` mutates among battery/USB/mains based on current source. The main logic sits in GPIO IRQ handlers `max8903_dcin()`, `max8903_usbin()`, and `max8903_fault()`, which update software state, drive charge-enable/current-limit selection pins, and notify the power-supply core. Integration is entirely platform/OF/GPIO/power-supply.

Risks/study notes: behavior depends heavily on DT GPIO polarity annotations; the code assumes active-low source-detect lines are already inverted by gpiolib. The `usus` GPIO is acquired but never used in the visible code, so suspend-related behavior appears incomplete here.
