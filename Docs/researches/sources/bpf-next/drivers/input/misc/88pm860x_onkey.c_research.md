# Research: sources/bpf-next/drivers/input/misc/88pm860x_onkey.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/misc/88pm860x_onkey.c`
Marvell 88PM860x ONKEY input driver. The threaded IRQ reads `PM8607_STATUS_2`, reports `KEY_POWER`, and re-enables long-onkey detection via `PM8607_WAKEUP`; probe selects the correct I2C client from the PM860x core and registers a one-key input device. Integration is as a platform child of the PM860x MFD with simple wakeup-flag PM hooks; the visible code has no explicit error handling on the status read path before reporting.
