# Research: sources/bpf-next/drivers/input/misc/88pm886-onkey.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/misc/88pm886-onkey.c`
Small Marvell 88PM886 power-key driver. It allocates an input device, requests a threaded IRQ with `IRQF_NO_SUSPEND`, reads `PM886_REG_STATUS1` through parent regmap, masks `PM886_ONKEY_STS1`, and reports `KEY_POWER`. Integration is a platform driver under the 88PM886 MFD; there is no separate PM or wake policy beyond the IRQ flags.
