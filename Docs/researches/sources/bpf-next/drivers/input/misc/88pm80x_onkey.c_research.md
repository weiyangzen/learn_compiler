# Research: sources/bpf-next/drivers/input/misc/88pm80x_onkey.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/misc/88pm80x_onkey.c`
Marvell 88PM80x ONKEY driver that reports `KEY_POWER` from PMIC status interrupts. Probe requests the PMIC IRQ, registers a single-key input device, and programs long-onkey detection plus an 8-second press interval through PM800 RTC misc registers. Integration is as a platform child of the 88PM800 MFD using regmap and PMIC-specific IRQ helpers; runtime behavior is simple and entirely driven by PMIC interrupt semantics.
