# Research: sources/bpf-next/drivers/gpu/drm/i915/display/skl_universal_plane.c

Source group: `group-001670-2bac7a729310`
Grouped report: `Docs/researches/groups/group-001670-2bac7a729310_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_universal_plane.c`

Purpose: platform-specific universal plane implementation for Skylake-through-Xe3 display pipelines. It validates framebuffer/rotation/modifier usage, computes surface offsets and AUX/CCS relationships, builds plane control words, programs plane registers via DSB, exposes DRM plane capabilities, and reconstructs inherited plane state from hardware.

Important symbols/configuration:
- Format tables: `skl_plane_formats`, `skl_planar_formats`, `glk_planar_formats`, `icl_sdr_*`, `icl_hdr_plane_formats` define per-generation advertised DRM formats.
- Format/control mapping: `skl_format_to_fourcc()`, `skl_plane_ctl_format()`, `skl_plane_ctl_tiling()`, `skl_plane_ctl_rotate()`, `icl_plane_ctl_flip()`.
- Platform capability helpers: `icl_is_nv12_y_plane()`, `icl_hdr_plane_mask()`, `icl_is_hdr_plane()`, `skl_plane_has_planar()`, `*_get_plane_formats()`, `*_plane_format_mod_supported()`.
- Validation path: `skl_plane_check_fb()`, `skl_plane_check_dst_coordinates()`, `skl_plane_check_nv12_rotation()`, `skl_check_plane_surface()`, `skl_plane_check()`.
- Surface/AUX math: `skl_calc_main_surface_offset()`, `skl_check_main_ccs_coordinates()`, `skl_plane_aux_dist()`, `skl_plane_surf_offset()`.
- Programming path split by generation: `skl_plane_update_noarm()/arm()` and `icl_plane_update_noarm()/arm()`, plus `*_disable_arm()`, `skl_write_plane_wm()`.
- Construction: `skl_universal_plane_create()` wires per-generation function pointers, caps, modifiers, rotations, color/scaling properties, async flip support, and damage clips.

Dependencies:
- DRM atomic/plane helpers and color APIs.
- i915 internal modules for framebuffer layout, power, FBC, PSR selective fetch, scaler programming, color pipelines, watermark state, display workarounds, and register I/O.
- Register definitions from `skl_universal_plane_regs.h`.

Integration role:
- Sits between generic DRM plane state and hardware programming.
- Consumes watermark/DDB decisions from `skl_watermark.c` through `crtc_state->wm.skl.*`.
- Coordinates with FBC, PSR2 selective fetch, CCS/clear-color handling, protected content (`decrypt`/`force_black`), and async flip infrastructure.

Risks:
- Heavy generation branching makes behavior easy to regress when adding new modifiers, formats, or display versions.
- Surface offset/AUX alignment code is subtle; CCS/NV12 offset mismatches can make planes unprogrammable or corrupt output.
- Many paths encode documented workarounds (`Wa_*`, `Display WA #...`); changing validation without preserving these can reintroduce underruns/faults.
- Initial plane readout only handles a constrained subset cleanly; unsupported inherited rotation/modifier combinations are dropped.

Study notes:
- Read `skl_plane_check()` first for the end-to-end validation flow.
- Then trace `skl_universal_plane_create()` to see how platform hooks switch across display generations.
- For programming order, compare `skl_*_update_*` vs `icl_*_update_*`; ICL adds color pipeline, HDR CSC, pixel normalizer, and selective fetch.
- `skl_get_initial_plane_config()` is useful for understanding the reverse mapping from register state back to DRM concepts.
