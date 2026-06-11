# Research: sources/bpf-next/drivers/power/reset/atc260x-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/atc260x-poweroff.c`
Purpose: power-off and restart support for Actions Semi ATC2603C/ATC2609A PMICs.

Important symbols/config: per-chip `*_do_poweroff()` routines set wakeup-source bits, select S3 vs deep sleep, then trigger restart or shutdown; `*_init()` programs default wake sources at probe; both SYS_OFF power-off and restart handlers are registered.

Dependencies/integration: depends on parent MFD `regmap`, power-supply status via `power_supply_is_system_supplied()`, and sys_off handlers.

Risks/study notes: chip-specific logic is duplicated rather than table-driven; final `ret` from probe is the second registration result, so an earlier registration failure can be logged then overwritten.
