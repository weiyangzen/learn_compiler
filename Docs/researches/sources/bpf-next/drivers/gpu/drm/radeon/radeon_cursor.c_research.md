# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_cursor.c

Source group: `group-001788-df463c3424f9`
Grouped report: `Docs/researches/groups/group-001788-df463c3424f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_cursor.c`
Purpose: hardware cursor management for Radeon CRTCs. It handles cursor lock/unlock, visibility, movement, BO pinning, hotspot/size updates, and reset after modeset.

Important symbols/configuration:
- Register-family split is explicit in nearly every function: DCE4 (`EVERGREEN_*`), AVIVO (`AVIVO_*`), and legacy (`RADEON_*`).
- Locking and visibility: `radeon_lock_cursor()`, `radeon_hide_cursor()`, `radeon_show_cursor()`.
- Positioning: `radeon_cursor_move_locked()` computes origin clipping, CRTC-relative offsets, AVIVO-specific surface coordinates, and legacy double-scan adjustment.
- Public APIs: `radeon_crtc_cursor_move()`, `radeon_crtc_cursor_set2()`, `radeon_cursor_reset()`.

Dependencies:
- Radeon CRTC/device structures, register access macros, GEM/BO helpers (`drm_gem_object_lookup`, `radeon_bo_pin_restricted`, `radeon_bo_unpin`).
- Cursor state is stored in `struct radeon_crtc` fields such as `cursor_addr`, `cursor_bo`, `cursor_width/height`, `cursor_hot_*`, and `cursor_out_of_bounds`.

Integration role:
- Provides the DRM cursor hooks with hardware programming and lifetime management of the cursor BO.
- Interacts closely with modeset state because cursor coordinates depend on CRTC origin and active mode.

Risks:
- Pre-DCE6 AVIVO has special boundary rules; the code manually shrinks/hides the cursor near frame edges when multiple CRTCs are enabled.
- Legacy cursor addressing is limited to a 27-bit offset, enforced by pin restriction.
- `hot_x`/`hot_y` are applied directly to position recomputation; incorrect caller values can shift the visible cursor unexpectedly.
- Hide/show correctness depends on `cursor_out_of_bounds` and current `cursor_bo` state staying consistent.

Study notes:
- `radeon_cursor_move_locked()` is the core routine; everything else mostly sets up state around it.
- The cursor BO transition path is: lookup -> reserve -> pin -> lock cursor -> maybe recompute geometry -> show -> unlock -> unpin old BO.
- Hardware differences are simple to spot because each register write path is split by `ASIC_IS_DCE4()` / `ASIC_IS_AVIVO()`.
