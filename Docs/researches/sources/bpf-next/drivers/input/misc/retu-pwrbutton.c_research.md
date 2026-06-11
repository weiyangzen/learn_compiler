# Research: sources/bpf-next/drivers/input/misc/retu-pwrbutton.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/retu-pwrbutton.c`
Threaded-IRQ power-button driver for Nokia Retu MFD hardware. `retu_pwrbutton_irq()` reads `RETU_REG_STATUS`, interprets inverted `RETU_STATUS_PWRONX`, and reports `KEY_POWER`; probe wires the parent `retu_dev` into `input_get_drvdata()`. Dependencies are the Retu MFD read API and platform IRQ provisioning. Integration is narrowly scoped and low risk, though it assumes status reads are reliable enough to derive both press and release from a single interrupt source.
