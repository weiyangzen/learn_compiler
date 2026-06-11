# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_cursor.c

Source group: `group-001650-ec8ba5b75df9`
Grouped report: `Docs/researches/groups/group-001650-ec8ba5b75df9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cursor.c`
- Purpose: Intel cursor plane implementation across multiple generations, including state checking, fast legacy updates, hardware programming, watermark programming, and plane creation.
- Important symbols: validation path `intel_check_cursor()`, gen-specific checks `i845_check_cursor()`/`i9xx_check_cursor()`, hardware arm paths `i845_cursor_update_arm()`/`i9xx_cursor_update_arm()`, PSR2 selective-fetch helpers, fastpath `intel_legacy_cursor_update()`, and factory `intel_cursor_plane_create()`.
- Configuration/details: only `DRM_FORMAT_ARGB8888` is supported (`intel_cursor_formats[]`); cursor size/alignment/stride rules vary by platform; rotation support is limited to `0` and `180` on newer gens; mode-config cursor bounds are set in `intel_cursor_mode_config_init()`.
- Dependencies: DRM atomic helpers/UAPI, framebuffer pin/unpin helpers, plane helpers, PSR/vblank logic, MMIO register definitions from `intel_cursor_regs.h`, watermark data (`skl_watermark.h`), and frontbuffer tracking.
- Integration role: this is the cursor-specific bridge between DRM plane state and hardware cursor registers. It also exposes legacy `.update_plane` behavior via `intel_legacy_cursor_update()`, including an optimized async-style path that bypasses full atomic commits when safe.
- Risks: heavy platform branching means behavior depends on display generation; fastpath is narrowly allowed and falls back for modesets/fastsets/joiner/shape changes; selective-fetch workarounds (`wa_16021440873`) and CHV pipe-C edge restrictions indicate hardware fragility around cursor movement.
- Study notes: the split between generic cursor validation and gen-specific control word generation is useful; trace `plane_state->ctl`, `plane_state->surf`, and `intel_cursor_position()` to understand what finally reaches MMIO.
