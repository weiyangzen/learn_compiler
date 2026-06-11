# Research: sources/bpf-next/arch/mips/bcm47xx/buttons.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm47xx/buttons.c`
Purpose: per-board GPIO key database and registration for BCM47xx devices. Important symbols: many `gpio_keys_button` tables, copy helper `bcm47xx_buttons_copy()`, `bcm47xx_buttons_register()`, static `"gpio-keys"` platform device. Dependencies: board enum from detection layer, GPIO-keys/input framework, dynamic `kmemdup` because source tables are `__initconst`. Integration: called late from `bcm47xx_register_bus_complete()`. Risks/study notes: board coverage is manual and incomplete by design; wrong board detection propagates directly into wrong GPIO semantics.
