# Research: sources/bpf-next/drivers/input/misc/atc260x-onkey.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/atc260x-onkey.c`
- Purpose: power-button driver for ATC260x PMICs.
- Important symbols: per-SoC `struct atc260x_onkey_params`, `atc2603x_onkey_hw_init()`, IRQ handler `atc260x_onkey_irq()`, delayed-release poll via `atc260x_onkey_query()`, and parent property `reset-time-sec`.
- Dependencies: ATC260x MFD/regmap, platform IRQs, input core.
- Integration role: configures press/reset timing bits, reports `KEY_POWER`, disables IRQs until the input device is opened, and synthesizes release by polling because hardware only interrupts on assertion.
- Risks: release detection is delayed by 200 ms work rescheduling; only two PMIC variants are handled; long-press reset policy is driven from parent firmware properties.
- Study notes: the interesting part is the split between immediate press IRQ and deferred release emulation.
