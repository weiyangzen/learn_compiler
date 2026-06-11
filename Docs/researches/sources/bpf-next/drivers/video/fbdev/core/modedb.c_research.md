# Research: sources/bpf-next/drivers/video/fbdev/core/modedb.c

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/modedb.c`
- Purpose: static mode database plus generic mode selection, conversion, and modelist management utilities.
- Important symbols: built-in `modedb[]`, optional `vesa_modes[]` and `dmt_modes[]`; selection/conversion APIs `fb_find_mode()`, `fb_try_mode()`, `fb_var_to_videomode()`, `fb_videomode_to_var()`, `fb_match_mode()`, `fb_find_best_mode()`, `fb_find_nearest_mode()`, `fb_add_videomode()`, `fb_delete_videomode()`, `fb_destroy_modelist()`, `fb_find_best_display()`.
- Configuration paths: VESA/DMT helper tables are compiled under `CONFIG_FB_MODE_HELPERS`; `fb_find_mode()` can invoke CVT generation through `fb_find_mode_cvt()`.
- Dependencies/integration: sits above driver `fb_check_var()` and below user mode strings / EDID-derived modelists; `fbmem.c`, `fbmon.c`, and sysfs mode handling all rely on these helpers.
- Risks: mode-string parser in `fb_find_mode()` is compact and stateful; return codes are semantic (`1` exact, `2` refresh ignored, `3` default, `4` any valid, `5` best-fit), so callers must not treat nonzero uniformly if they care which fallback happened.
- Study notes: the file mixes immutable tables with generic algorithms; focus on helper APIs rather than memorizing the database contents.
