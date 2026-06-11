# Research: sources/bpf-next/arch/xtensa/platforms/xtfpga/lcd.c

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/lcd.c`
- Purpose: low-level driver for the XTFPGA character LCD module.
- Important symbols/config: MMIO command/data addresses from `CONFIG_XTFPGA_LCD_BASE_ADDR`; init sequence constants like `LCD_DISPLAY_MODE8BIT`, `LCD_DISPLAY_MODE4BIT`, `LCD_CLEAR`; `lcd_put_byte()` handles 8-bit vs nibble access based on `CONFIG_XTFPGA_LCD_8BIT_ACCESS`.
- Dependencies: Linux delay helpers, `WRITE_ONCE`, board MMIO mapping, optional API header.
- Integration role: `arch_initcall(lcd_init)` initializes the display early and exports the simple text/shift helpers used by platform power-off paths.
- Risks/study notes: timings are hard-coded; function parameters use mutable `char *` though strings are often literals; direct MMIO writes assume the panel is already accessible and need no status polling.
