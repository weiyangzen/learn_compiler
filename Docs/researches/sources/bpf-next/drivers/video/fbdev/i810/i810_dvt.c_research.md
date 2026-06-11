# Research: sources/bpf-next/drivers/video/fbdev/i810/i810_dvt.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/i810/i810_dvt.c`
- Purpose: discrete timing path for i810, driven by a large static `std_modes[]` table of hardware register presets and watermark values.
- Important symbols: `std_modes[]` contains full `struct mode_registers` presets; `round_off_xres()` and `round_off_yres()` quantize requests to fixed 4:3 modes; `i810fb_find_best_mode()` chooses a table entry; `i810fb_encode_registers()` and `i810fb_fill_var_timings()` translate between fb vars and register presets.
- Dependencies: shares `struct mode_registers`, `struct i810fb_par`, and fb timing types from the main driver headers.
- Integration role: selected when `IS_DVT` is true in `i810_main.h` (that is, when GTF support is not compiled in). `decode_var()` in `i810_main.c` calls these helpers.
- Risks/study notes: `i810fb_find_best_mode()` ignores `yres` and only keys on horizontal register shape plus pixclock, so mode selection is coarse. Its `diff` handling is suspicious for entries with `std_modes[i].pixclock > pixclock`. In `i810fb_fill_var_timings()`, `if (~(std_modes[mode].msr & ...))` looks logically wrong and likely always sets sync flags.
