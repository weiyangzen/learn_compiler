# Research: sources/bpf-next/drivers/video/fbdev/core/fbcon_rotate.h

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fbcon_rotate.h`
- Purpose: rotation helper header for framebuffer console backends.
- Important symbols: `GETVYRES()`/`GETVXRES()` choose visible vs virtual dimensions based on scroll mode and xpan availability; `fbcon_rotate_font()` declaration; backend selectors `fbcon_set_bitops_{cw,ud,ccw}` or no-op stubs when rotation support is disabled.
- Dependencies/integration: included by `fbcon.c` and rotation backend files; its macros encode the coupling between scrolling mode and rotation coordinate systems.
- Risks: `GETVXRES/GETVYRES` subtly depend on `fb_scrollmode()` semantics; wrong selection would break cursor/pan math only in some modes, making regressions hard to spot.
- Study notes: read together with `fbcon.h` to understand how scroll mode affects rotated addressing.
