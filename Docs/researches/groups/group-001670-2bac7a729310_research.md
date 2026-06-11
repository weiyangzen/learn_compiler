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

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_universal_plane.h`

Purpose: public interface for the SKL/ICL universal plane implementation.

Important symbols/configuration:
- Creation and boot-state helpers: `skl_universal_plane_create()`, `skl_get_initial_plane_config()`, `skl_fixup_initial_plane_config()`.
- Reusable helpers exported to other display code: `skl_format_to_fourcc()`, `skl_calc_main_surface_offset()`, `icl_link_nv12_planes()`, `icl_is_nv12_y_plane()`, `icl_hdr_plane_mask()`, `icl_is_hdr_plane()`, `skl_plane_aux_dist()`.

Dependencies:
- Forward declarations for `intel_display`, `intel_crtc`, `intel_plane_state`, `skl_ddb_entry`, `skl_wm_level`, `pipe`, and `plane_id`.

Integration role:
- Allows other display components to create planes, inspect inherited hardware state, link split NV12 planes, and reuse surface/AUX helpers without pulling in the large `.c` implementation.

Risks:
- Small header, but exported helpers expose generation-specific semantics; callers must already understand the HDR/NV12 plane split model.

Study notes:
- Use this as the map of cross-file entry points from `skl_universal_plane.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_universal_plane_regs.h`

Purpose: MMIO register and bitfield definitions for SKL-family plane, color, watermark, selective-fetch, and pixel-normalization registers.

Important symbols/configuration:
- Address constructors: `_SKL_PLANE`, `_SKL_PLANE_DW`, `_SEL_FETCH`, and `_MMIO_*` wrappers abstract plane/pipe register spacing.
- Core plane registers: `PLANE_CTL`, `PLANE_STRIDE`, `PLANE_POS`, `PLANE_SIZE`, `PLANE_SURF`, `PLANE_OFFSET`, `PLANE_AUX_DIST`, `PLANE_AUX_OFFSET`, `PLANE_CUS_CTL`, `PLANE_COLOR_CTL`.
- Format/feature bits: `PLANE_CTL_FORMAT_*`, tiling enums, decompression enable bits, alpha/rotation/flip flags, async update bits.
- Color pipeline registers: `PLANE_INPUT_CSC_*`, `PLANE_PRE_CSC_GAMC_*`, `PLANE_POST_CSC_GAMC_*`, `PLANE_CSC_*`.
- Watermark/DDB registers: `PLANE_WM*`, `PLANE_BUF_CFG`, `PLANE_NV12_BUF_CFG`, `PLANE_MIN_BUF_CFG`.
- PSR2 selective fetch and FBC-related normalization: `SEL_FETCH_PLANE_*`, `PLANE_PIXEL_NORMALIZE`.

Dependencies:
- `intel_display_reg_defs.h` macros like `_PIPE`, `_PLANE`, `_PICK`, `REG_FIELD_PREP`, `REG_BIT`.

Integration role:
- Shared hardware contract used by plane programming, watermark programming, and state readout code.
- Encodes generation overlays in bit definitions, e.g. `PLANE_CTL_FORMAT_MASK_SKL` vs `PLANE_CTL_FORMAT_MASK_ICL`, and `PLANE_CTL_TILED_YF == PLANE_CTL_TILED_4`.

Risks:
- Same bit positions are reused with generation-dependent meanings; callers must gate usage carefully by `DISPLAY_VER`.
- Register naming spans pre-ICL, ICL+, TGL+, and Xe3 paths, so wrong helper selection can silently program invalid state.

Study notes:
- Cross-check this header while reading `skl_plane_ctl*()`, `skl_write_plane_wm()`, and `skl_get_initial_plane_config()`; those functions are effectively the executable interpretation of these bitfields.

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_watermark.c`

Purpose: computes, allocates, programs, verifies, and sanitizes SKL-family plane watermarks and DDB/DBUF state, while also controlling SAGV, MBUS joining, and related latency bookkeeping.

Important symbols/configuration:
- Global DBUF state: `struct intel_dbuf_state` tracks per-pipe DDB ranges, slice assignments, enabled slices, MBUS-join state, and `mdclk_cdclk_ratio`.
- Watermark math: `struct skl_wm_params`, `skl_compute_wm_params()`, `skl_compute_plane_wm()`, `skl_compute_wm_levels()`, `skl_compute_transition_wm()`.
- Plane/pipe builders: `skl_build_plane_wm()`, `icl_build_plane_wm()`, `skl_build_pipe_wm()`, `skl_compute_wm()`.
- DDB allocation: `skl_crtc_allocate_ddb()`, `skl_crtc_allocate_plane_ddb()`, `skl_compute_ddb()`, `skl_ddb_allocation_overlaps()`.
- DBUF slice policy tables: `icl_allowed_dbufs`, `tgl_allowed_dbufs`, `dg2_allowed_dbufs`, `adlp_allowed_dbufs`; `skl_compute_dbuf_slices()` selects per-platform mapping.
- SAGV/IPC control: `intel_has_sagv()`, `intel_sagv_pre/post_plane_update()`, `skl_sagv_enable()/disable()`, `skl_watermark_ipc_*()`.
- State readback/debug/verification: `skl_wm_get_hw_state()`, `intel_wm_state_verify()`, debugfs handlers, verbose `skl_print_wm_changes()`.

Dependencies:
- Consumes plane state from `intel_plane`, scaler limits from `skl_scaler`, register definitions from `skl_universal_plane_regs.h` and `skl_watermark_regs.h`, power and pcode accessors, DRAM info, CDCLK state, VRR/prefill helpers, and atomic global-state infrastructure.

Integration role:
- Produces `crtc_state->wm.skl.*` data consumed by plane update code in `skl_universal_plane.c`.
- Mediates between abstract plane visibility/data rate and hardware DBUF/DDB programming limits.
- Coordinates platform power-saving features with display safety constraints.

Risks:
- The logic mixes exact formulas, heuristics, and many generation/workaround branches; small changes can create underruns or reject valid modes.
- DDB allocation depends on global cross-pipe state and serialization; async flip explicitly blocks DDB/WM changes.
- BIOS/hardware sanitization paths (`skl_dbuf_sanitize()`, `skl_mbus_sanitize()`) show inherited state can be invalid in practice.
- Several comments call out incomplete understanding or heuristic assumptions, especially around ICL slice rules, prefill, and method selection.

Study notes:
- Read in layers: watermark math helpers, then plane/pipe build functions, then DDB allocation, then SAGV/MBUS orchestration.
- `skl_compute_wm()` is the high-level entry point for atomic check; it reveals ordering: build raw WMs -> compute DDB -> select SAGV WM set -> mark affected planes.
- `intel_wm_state_verify()` is useful for understanding what the software considers architecturally significant.

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_watermark.h`

Purpose: interface for watermark, DBUF, DDB, SAGV, and related helper operations.

Important symbols/configuration:
- SAGV/public WM APIs: `intel_sagv_pre_plane_update()`, `intel_sagv_post_plane_update()`, `intel_crtc_can_enable_sagv()`, `intel_has_sagv()`.
- DDB/DBUF helpers: `skl_ddb_dbuf_slice_mask()`, `skl_ddb_allocation_overlaps()`, `intel_atomic_get_dbuf_state()`, `intel_dbuf_*`.
- WM lifecycle: `skl_wm_init()`, `intel_wm_state_verify()`, `skl_wm_crtc_disable_noatomic()`, `skl_wm_plane_disable_noatomic()`.
- IPC/debug: `skl_watermark_ipc_init()`, `skl_watermark_ipc_update()`, `skl_watermark_debugfs_register()`.
- Plane-side consumers: `skl_plane_wm_level()`, `skl_plane_trans_wm()`, `skl_plane_relative_data_rate()`, `skl_wm0_prefill_lines*()`.

Dependencies:
- Forward declarations for atomic/crtc/plane/display state types.

Integration role:
- Connects watermark computation code to plane programming, CDCLK/PM demand management, debugfs, and atomic global state management.

Risks:
- API surface spans both policy and hardware-state helpers; misuse could couple unrelated subsystems too tightly.

Study notes:
- This header is the best summary of what other display files are expected to call into `skl_watermark.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_watermark_regs.h`

Purpose: register definitions for MBUS, DBUF slice control, watermark latency reporting, and package C latency programming.

Important symbols/configuration:
- MBUS controls: `PIPE_MBUS_DBOX_CTL`, `MBUS_CTL`, with credits, hashing mode, join enable, joined-pipe selection, and translation throttle fields.
- DBUF slice control: `DBUF_CTL_S(slice)` with power state/request and tracker/min-tracker service fields.
- Watermark latency registers: `MTL_LATENCY_LP0_LP1`, `LP2_LP3`, `LP4_LP5`, `MTL_LATENCY_SAGV`.
- Package C latency: `LNL_PKG_C_LATENCY`, `LNL_ADDED_WAKE_TIME_MASK`, `LNL_PKG_C_LATENCY_MASK`.

Dependencies:
- `intel_display_reg_defs.h` for MMIO and field macros.

Integration role:
- Hardware description used by `skl_watermark.c` for reading latency tables, programming MBUS/DBUF behavior, and writing package C constraints.

Risks:
- Some fields are generation-specific aliases with different bit widths (`XE3P_*` vs earlier `MBUS_TRANSLATION_THROTTLE_MIN_*`, `DBUF_MIN_TRACKER_STATE_SERVICE_*`).

Study notes:
- Pair this with `pipe_mbus_dbox_ctl()`, `intel_dbuf_mdclk_cdclk_ratio_update()`, and `skl_setup_wm_latency()` to see how abstract watermark/DBUF policy reaches hardware.

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_clock.c`

Purpose: Valleyview clock-query helpers that read sideband/CCK registers and cache stable display clock frequencies.

Important symbols/configuration:
- `vlv_clock_get_hpll_vco()` reads `CCK_FUSE_REG`, decodes HPLL VCO via `vco_freq[]`, and caches `display->vlv_clock.hpll_freq`.
- `vlv_clock_get_cck()` is the common divider-based reader for CCK-controlled clocks, warning if status indicates an update in progress.
- Derived clock getters: `vlv_clock_get_hrawclk()`, `vlv_clock_get_czclk()`, `vlv_clock_get_cdclk()`, `vlv_clock_get_gpll()`; `czclk` is cached similarly to HPLL.

Dependencies:
- `vlv_sideband.h` for `vlv_cck_get/read/put` and register constants.
- `intel_display_types.h` / `intel_display_core.h` for `intel_display` and cached clock storage.

Integration role:
- Provides low-level frequency discovery to other VLV display code without exposing raw sideband access everywhere.

Risks:
- File-level FIXME notes caching is implicit and timing-sensitive: the first read must happen while hardware registers are readable and stable.
- Divider/status mismatch only warns; callers still receive computed values.

Study notes:
- The helper pattern is simple: read reference clock once, then derive downstream clocks via sideband dividers. The comments indicate initialization ordering is the real maintenance concern.

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_clock.h`

Purpose: declaration layer for VLV clock helpers, with `#ifdef I915` stubs when the driver body is not built.

Important symbols/configuration:
- Public getters: `vlv_clock_get_hpll_vco()`, `vlv_clock_get_hrawclk()`, `vlv_clock_get_czclk()`, `vlv_clock_get_cdclk()`, `vlv_clock_get_gpll()`.
- Non-`I915` builds get inline zero-return stubs.

Dependencies:
- Only forward-declares `struct drm_device`.

Integration role:
- Lets other display code call clock helpers unconditionally while preserving buildability in configurations where i915 implementation is absent.

Risks:
- Stubbed zero-return behavior is safe for linking but would be invalid if a non-I915 caller expected real clock data at runtime.

Study notes:
- Minimal header; the important design choice is the conditional stub strategy rather than the declarations themselves.
