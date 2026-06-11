# Research: sources/bpf-next/drivers/input/misc/axp20x-pek.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/axp20x-pek.c`
- Purpose: power-button driver for AXP20x/AXP221 PMIC families, with startup/shutdown timing sysfs controls.
- Important symbols: `struct axp20x_time`, `struct axp20x_info`, sysfs attrs `startup`/`shutdown`, IRQ handler `axp20x_pek_irq()`, and Cherry Trail suppression logic in `axp20x_pek_should_register_input()`.
- Dependencies: AXP20x MFD/regmap IRQ domain, platform IRQ names `PEK_DBR`/`PEK_DBF`, ACPI/platform helpers.
- Integration role: exposes `KEY_POWER`, maps timing registers to human-readable milliseconds, and handles wakeup/suspend behavior for the PMIC button IRQs.
- Risks: timing stores choose the nearest supported register encoding rather than rejecting unsupported values; sysfs write path collapses regmap errors to `-EINVAL`; some platforms intentionally skip input registration to avoid duplicate power-button reporting.
- Study notes: the driver mixes PMIC configuration with input-event reporting, and the AXP288 path has extra suspend cleanup to suppress stale wakeup presses.
