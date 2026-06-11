# Research: sources/bpf-next/drivers/reset/reset-ma35d1.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-ma35d1.c`
Purpose: MA35D1 reset controller with a large static register/bit map and restart support.

Important symbols/configuration: `ma35d1_reset_map[]` is the authoritative ID-to-register mapping; `ma35d1_reset_update()` performs locked RMW on the target register; `MA35D1_RESET_CHIP` is used by the restart handler to trigger a whole-chip reset.

Dependencies/integration: Builtin platform driver with one MMIO window; OF node is mandatory; restart uses `devm_register_sys_off_handler()`.

Risks/study notes: Bounds are checked with `WARN_ON_ONCE(id >= ARRAY_SIZE(...))`. Since `nr_resets` comes from dt-bindings count, table/order drift would be dangerous.
