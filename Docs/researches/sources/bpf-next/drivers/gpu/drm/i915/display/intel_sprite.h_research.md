# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite.h

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite.h`
- Purpose: public header for sprite-plane creation and a few shared validation/timing helpers.
- Important symbols: `intel_sprite_plane_create()`, `intel_plane_check_src_coordinates()`, `chv_plane_check_rotation()`, and per-platform CDCLK helpers for IVB/HSW/VLV.
- Dependencies: forward declarations only; full type details live elsewhere in i915 display code.
- Integration role: gives other display modules access to sprite-plane construction and a few checks without exposing implementation details from `intel_sprite.c`.
- Risks: the `#ifdef I915` split changes behavior significantly; non-I915 builds get a stubbed `intel_sprite_plane_create()` returning `NULL`, so callers must tolerate that build-time configuration.
- Study notes: this file is mainly an API boundary; pair it with `intel_sprite.c` to see which helpers are intended to be reused outside the implementation unit.
