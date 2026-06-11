# Research: sources/bpf-next/arch/arm/mach-omap1/board-sx1.h

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/board-sx1.h`
Purpose: SX1 board register/bit definitions for the Sofia PM/light controller plus exported helper prototypes. Important symbols: `SOFIA_*` register addresses and bit masks, backlight/keylight/USB/MMI helper declarations, MMC init prototype. Integration role: shared board ABI between `board-sx1.c`, `board-sx1-mmc.c`, and possible drivers. Risks/study notes: tight coupling to a specific I2C device address/register map.
