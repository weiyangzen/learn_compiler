# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite.c

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite.c`
- Purpose: implements i915 overlay/sprite plane support across several hardware generations (`g4x/ilk/snb`, `ivb/hsw/bdw`, `vlv/chv`), including plane validation, register programming, format selection, color handling, and plane object creation.
- Important symbols: per-platform control-word builders (`vlv_sprite_ctl()`, `ivb_sprite_ctl()`, `g4x_sprite_ctl()`), min-CDCLK calculators (`vlv_plane_min_cdclk()`, `ivb_plane_min_cdclk()`, `hsw_plane_min_cdclk()`, `g4x_sprite_min_cdclk()`), update paths split into `update_noarm` vs `update_arm`, and the factory `intel_sprite_plane_create()`.
- Color/config logic: CHV pipe B gets explicit CSC programming via `chv_sprite_update_csc()`. VLV/CHV also use CLRC and gamma helpers for YUV range expansion and linear gamma. IVB/HSW have sprite gamma handling, including the FP16 amplitude workaround in `ivb_sprite_linear_gamma()`.
- Dependencies: DRM atomic/plane helpers, DRM fourcc/color APIs, framebuffer helpers like `intel_fb_xy_to_linear()`, power/uncore MMIO access via `intel_de_{read,write}_fw()`, and register encodings from `intel_sprite_regs.h`.
- Integration role: binds hardware-specific callbacks into `struct intel_plane`, exposes supported formats/modifiers/rotations/color properties to DRM, and enforces plane-specific constraints before atomic commit.
- Risks: many platform-specific branches with subtly different register semantics; several comments note single-buffered registers, so updates may not be fully atomic; scaling and stride limits are hardware-specific and easy to regress; CHV cannot combine rotate-180 with reflect-X; unsupported formats fall into `MISSING_CASE()` and return `0`, which is a hard failure path.
- Study notes: the creation path is the best entry point. Follow `intel_sprite_plane_create()` to see which ops each platform gets, then map `*_ctl()` bit assembly to `intel_sprite_regs.h`, and finally inspect `*_check()` to understand what userspace requests are rejected before programming.
