# Research: sources/bpf-next/drivers/mfd/wm5102-tables.c

Source group: `group-002297-196fcff7733e`
Grouped report: `Docs/researches/groups/group-002297-196fcff7733e_research.md`

## `sources/bpf-next/drivers/mfd/wm5102-tables.c`
Purpose: Pure data/support file for WM5102/Arizona-family devices. It provides silicon revision patch tables, regmap IRQ chip descriptions, large register-default tables, and SPI/I2C regmap configurations.

Important symbols/configuration:
- `wm5102_reva_patch[]` / `wm5102_revb_patch[]` are revision-specific bypass-write patch sequences.
- `wm5102_patch(struct arizona *arizona)` selects the patch based on `arizona->rev` and applies it with `regmap_multi_reg_write_bypassed()`.
- `wm5102_aod` and `wm5102_irq` define two `regmap_irq_chip`s: one for always-on-domain wake events, one for the main five-register interrupt bank.
- `wm5102_reg_default[]` is a very large reset/default cache table spanning clocks, mixers, AIFs, Slimbus, DSP, EQ/DRC, GPIO, interrupts, and more.
- `wm5102_readable_register()` and `wm5102_volatile_register()` encode the register access policy, including several large memory-mapped address windows.
- `wm5102_spi_regmap` vs `wm5102_i2c_regmap` differ mainly in SPI `pad_bits = 16`; both export the same readable/volatile/default metadata.

Dependencies and integration role:
- Depends on Arizona core/register headers and regmap infrastructure.
- This file is shared infrastructure consumed by parent bus drivers and functional children elsewhere; it defines much of the software-visible register ABI.

Risks:
- The access-policy functions are huge manually maintained switch statements; omissions or stale ranges would cause subtle regmap cache or access bugs.
- Patch contents are opaque magic values; correctness depends on matching silicon revision precisely.
- Default table size makes drift against hardware documentation a maintenance risk.

Study notes:
- This is primarily a reference file: study it to understand register layout, default cache assumptions, and interrupt topology before reading functional WM5102 drivers.
- The SPI/I2C regmap configs are the most reusable interface here; nearly everything else is static data feeding regmap and Arizona core logic.
