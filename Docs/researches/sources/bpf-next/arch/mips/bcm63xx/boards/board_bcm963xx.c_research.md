# Research: sources/bpf-next/arch/mips/bcm63xx/boards/board_bcm963xx.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/boards/board_bcm963xx.c`
Purpose: large legacy board database plus staged board init for BCM963xx systems. Important symbols: many `struct board_info` instances, board lookup array `bcm963xx_boards`, `board_prom_init()`, `board_setup()`, `board_register_devices()`, fallback WLAN `ssb_sprom`. Dependencies: flash/NVRAM parsing, CPU ID, GPIO mode registers, multiple device registration helpers. Integration: chooses board by CFE/NVRAM/HCS name, validates CPU, then registers UART/ENET/SPI/flash/LEDs/etc. Risks/study notes: board match is by first 16 bytes of name; pinmux is set very early to satisfy PCI init timing; unsupported/unknown boards degrade to later panic.
