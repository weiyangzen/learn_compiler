# Research: sources/bpf-next/drivers/video/fbdev/platinumfb.h

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/platinumfb.h`
- Purpose: hardware description and timing table header for `platinumfb`.
- Important symbols/configuration: register structs `cmap_regs`, `preg`, `platinum_regs`; timing payload `struct platinum_regvals`; per-mode tables `platinum_reg_init_*`, registry array `platinum_reg_init[]`, and `vmode_attrs[]`; divider constants `DIV2`, `DIV4`, `DIV8`, `DIV16`.
- Dependencies: the header expects `VMODE_*`, `CMODE_*`, and `VMODE_MAX` definitions from the including driver context.
- Integration role: acts as the board-specific ROM replacement: it encodes pixel clocks, pitches, offsets, DAC control, and register images for every supported mode.
- Risks: data is mutable rather than `const`; several entries are explicitly approximate or duplicated, e.g. mode 9 is copied from mode 10 and two 1024x768@75 variants exist; correctness depends entirely on these tables matching the hardware.
- Study notes: `fb_offset`, `pitch[]`, `offset[]`, `mode[]`, and `clock_params[][]` are consumed directly by `platinum_set_hardware()` and `set_platinum_clock()`.
