# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_board.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_board.h`
Minimal BCM63xx board setup interface. It declares `board_get_name()`, `board_prom_init()`, `board_setup()`, and `board_register_devices()`. Integration role is the outward-facing contract between generic arch code and BCM63xx board support. Study note: this file contains no policy or data definitions, only lifecycle hooks.
