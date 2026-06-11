# Research: sources/bpf-next/arch/sh/boards/mach-migor/lcd_qvga.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-migor/lcd_qvga.c`
Purpose: panel-specific initialization for the Migo-R QVGA module over a SYS-80 16-bit interface. Important symbols: `adjust_reg18()` remaps 16-bit register/data words onto the LCDC’s 18-bit wiring, `read_reg16()` expects device code `0x1505`, and `migor_lcd_qvga_setup()` executes several hard-coded “magic” register sequences before clearing GRAM. Dependencies/integration: hooked from `setup.c` via `panel_cfg.setup_sys`. Risks/study: data-lane bit-shuffling is hardware-specific and easy to break; the clear loop assumes 256 words per line, which is explicitly called out.
