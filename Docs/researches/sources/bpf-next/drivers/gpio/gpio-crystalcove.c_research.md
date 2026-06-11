# Research: sources/bpf-next/drivers/gpio/gpio-crystalcove.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-crystalcove.c`
Intel Crystal Cove PMIC GPIO driver with 95 exposed lines, but only 16 physical GPIOs and one special virtual panel-control GPIO get real register translations. `to_reg()` is the key hardware map, GPIO ops use `regmap`, and IRQ support is implemented with a threaded parent IRQ plus deferred bus-locked register updates (`UPDATE_IRQ_TYPE`, `UPDATE_IRQ_MASK`). Risks/study: unsupported virtual GPIOs mostly no-op by returning 0, interrupt support only applies to the first 16 hardware GPIOs, and both GPIO/IRQ behavior is tightly coupled to PMIC register layout from the parent MFD.
