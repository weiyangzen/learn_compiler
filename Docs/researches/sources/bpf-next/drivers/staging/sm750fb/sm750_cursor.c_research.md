# Research: sources/bpf-next/drivers/staging/sm750fb/sm750_cursor.c

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/sm750_cursor.c`
- Purpose: hardware cursor programming for SM750-family display channels.
- Important symbols/configuration: cursor register offsets local to per-channel cursor MMIO window (`HWC_ADDRESS`, `HWC_LOCATION`, `HWC_COLOR_*`); exported routines for enable/disable, size, position, color, and cursor bitmap upload (`sm750_hw_cursor_set_data`, `sm750_hw_cursor_set_data2`).
- Dependencies: `struct lynx_cursor` from `sm750.h`, fb cursor ROP constants, MMIO write helpers.
- Integration role: used by `lynxfb_ops_cursor()` and initialization code in `sm750.c`.
- Risks: `poke32` macro depends on a local variable named `cursor`; `sm750_hw_cursor_set_data2()` line-wrap logic uses `if (!(i & (pitch - 1)))`, which appears inconsistent with the first implementation’s end-of-row test and may advance rows incorrectly; no bounds checks against `cursor->max_w/max_h` inside data upload functions.
- Study notes: the cursor bitmap is stored in 2-bit-per-pixel hardware format, and the conversion from fb cursor mask/color bits is the main thing to understand.
