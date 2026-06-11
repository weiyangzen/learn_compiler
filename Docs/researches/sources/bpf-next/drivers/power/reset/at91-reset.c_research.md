# Research: sources/bpf-next/drivers/power/reset/at91-reset.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/at91-reset.c`
Purpose: AT91/SAMA5/SAMA7 restart driver plus optional per-device reset-controller support and power-on-reason sysfs.

Important symbols/config: `struct at91_reset` holds restart controller, RAM controllers, optional device-reset register block, notifier, and match-data-driven `reset_args`; `at91_reset()` assembly disables SDRAM access, powers RAM down, then writes `AT91_RSTC_CR`; `at91_rcdev_init()` exposes reset lines for SoCs like `sama7g5`; `power_on_reason` sysfs reports decoded reset cause.

Dependencies/integration: restart handler registration, reset-controller framework, DT match data, slow clock, `power_on_reason` string constants, and RAMC compatibles.

Risks/study notes: behavior changes by compatible, including a special `sam9x60` mode-register write; sysfs file creation happens after handler registration, so partial init is possible if that step fails; RAM-controller discovery is global DT scanning, not local child lookup.
