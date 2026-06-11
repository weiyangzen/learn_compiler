# Research: sources/bpf-next/drivers/video/fbdev/core/fbcon.h

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fbcon.h`
- Purpose: shared internal interface for fbcon core and renderer backends.
- Important symbols: `struct fbcon_display` stores per-VC mode/font/scroll/rotation state; `struct fbcon_bitops` is the renderer vtable (`bmove`, `clear`, `putcs`, `cursor`, `update_start`, `rotate_font`); `struct fbcon_par` is per-`fb_info` runtime state including cached `var`, cursor work/state, rotation cache, and active `bitops`.
- Configuration hooks: `scrollmode` exists only with `CONFIG_FRAMEBUFFER_CONSOLE_LEGACY_ACCELERATION`; rotated font cache exists only with `CONFIG_FRAMEBUFFER_CONSOLE_ROTATION`; tileblit entrypoint is declared only under `CONFIG_FB_TILEBLITTING`.
- Dependencies/integration: includes VT/font/workqueue types and exposes helpers used across the fbcon split files: attribute decoding macros, `mono_col()`, `fb_scrollmode()`, `real_y()`, `get_attribute()`, `FBCON_SWAP()`.
- Risks: `FBCON_SWAP()` and `real_y()` are tiny but central correctness helpers; mistakes in these semantics would corrupt coordinates across all rotated/panned paths.
- Study notes: this header defines the contract that `fbcon.c` drives and `fbcon_{cw,ud,ccw}.c` implement.
