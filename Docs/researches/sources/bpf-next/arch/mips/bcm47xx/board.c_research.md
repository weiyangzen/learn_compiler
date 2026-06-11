# Research: sources/bpf-next/arch/mips/bcm47xx/board.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm47xx/board.c`
Purpose: board identification from BCM47xx NVRAM key/value combinations. Important symbols: many static lookup tables keyed by NVRAM fields, `bcm47xx_board_get_nvram()`, cached store `bcm47xx_board`, exported getters. Dependencies: `bcm47xx_nvram_getenv`, `bcm47xx_board.h` enums, string helpers like `strstarts`/`strscpy`. Integration: feeds board-specific LEDs/buttons/workarounds and machine naming. Risks/study notes: detection is order-sensitive and table-driven; there is at least one suspicious condition in `hardware_version` + `boardnum` matching using `!strstarts(...)` that looks unintuitive and worth reviewing carefully.
