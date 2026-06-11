# Research: sources/bpf-next/drivers/input/misc/stpmic1_onkey.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/stpmic1_onkey.c`
STPMIC1 on-key driver that configures PMIC power-off timing/pad behavior via `regmap`, then reports `KEY_POWER` from separate falling/rising interrupts. Key items are `struct stpmic1_onkey`, property parsing for `power-off-time-sec`, `st,onkey-clear-cc-flag`, `st,onkey-pu-inactive`, and wakeup handling in suspend/resume. Dependencies are parent `stpmic1` regmap access, platform IRQ names, input core, and device properties. Integration role combines input and PMIC setup; main study point is that this driver changes PMIC behavior during probe, not just event reporting.
