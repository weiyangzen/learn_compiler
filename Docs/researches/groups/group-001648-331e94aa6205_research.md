## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_bw.c`
- Purpose: implements i915 display memory-bandwidth management, especially SAGV/QGV point selection and validation during atomic commits. It computes per-platform bandwidth limits, tracks active planes/data rate, and programs/restricts memory operating points through PCODE or MMIO.
- Important state/symbols: `struct intel_bw_state` is the global atomic object, carrying `pipe_sagv_reject`, `active_pipes`, `qgv_point_peakbw`, `qgv_points_mask`, per-pipe `data_rate[]`, and `num_active_planes[]`. `struct intel_qgv_info` and `struct intel_sa_info` encode memory-timing/bandwidth model inputs. Platform SA presets like `tgl_sa_info`, `mtl_sa_info`, `xe2_hpd_sa_info` drive the formulas.
- Core logic: `intel_bw_init_hw()` selects platform-specific bandwidth model setup (`icl_get_bw_info()`, `tgl_get_bw_info()`, `dg2_get_bw_info()`, `xe2_hpd_get_bw_info()`). `intel_bw_atomic_check()` updates global BW state from per-CRTC data, checks SAGV eligibility, then picks allowed QGV/PSF points via `icl_find_qgv_points()` or `mtl_find_qgv_points()`. Pre/post plane update hooks (`icl_sagv_pre_plane_update()`, `icl_sagv_post_plane_update()`) enforce the required “mask before update, unmask after update” sequence.
- Dependencies/integration: depends on DRM atomic global state helpers, `intel_crtc_bw_*()` inputs, DRAM description from `intel_dram_info()`, PCODE helpers (`intel_parent_pcode_*`), MMIO/uncore reads, and PM-demand users through `intel_bw_pmdemand_needs_update()` / `intel_bw_qgv_point_peakbw()`.
- Risks: heavy platform/version branching means correctness depends on exact `DISPLAY_VER()` and platform flags; several formulas are heuristic or partially documented (`FIXME` around burst-length logic). Failures to read QGV/PSF info degrade capability; unsupported configurations return `-EINVAL`. Serialization around global state is critical because QGV masks are hardware-global and can change across nonblocking commits.
- Study notes: useful entry points are `intel_bw_init_hw()`, `intel_bw_atomic_check()`, `intel_bw_can_enable_sagv()`, and the QGV readers (`dg1_mchbar_read_qgv_point_info()`, `icl_pcode_read_qgv_point_info()`, `mtl_read_qgv_point_info()`). The distinction between “allowed points” and the stored “mask of points to disable” is central.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_bw.h`
- Purpose: public interface for the display bandwidth subsystem.
- Important symbols: global-state accessors `intel_atomic_get_old_bw_state()`, `intel_atomic_get_new_bw_state()`, `intel_atomic_get_bw_state()`, lifecycle hooks `intel_bw_init_hw()`, `intel_bw_init()`, `intel_bw_update_hw_state()`, and atomic validation `intel_bw_atomic_check()`.
- Integration role: exposes SAGV/QGV coordination hooks to the display atomic pipeline via `icl_sagv_pre_plane_update()`, `icl_sagv_post_plane_update()`, `intel_bw_pmdemand_needs_update()`, and `intel_bw_qgv_point_peakbw()`.
- Risks/study notes: the header intentionally keeps `struct intel_bw_state` opaque; understanding behavior requires reading `intel_bw.c`. API consumers must treat BW state as a global atomic object, not a per-CRTC resource.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_casf.c`
- Purpose: implements CASF (Content Adaptive Sharpness Filter) support introduced for newer hardware. It programs a sharpening LUT, computes filter coefficients, reserves scaler resources, and enables/disables the hardware block.
- Important symbols/configuration: `sharpness_lut[]` is a one-time programmed default lookup table; `filtercoeff_1/2/3` are 7-tap presets selected by output resolution; `intel_casf_compute_config()` maps user `sharpness_strength` into hardware 4.4 fixed-point form and derives `win_size`.
- Core logic: `intel_casf_compute_win_size()` chooses 3x3/5x5/7x7 based on pixel count thresholds. `intel_casf_scaler_compute_config()` normalizes the chosen filter coefficients and converts them into scaler coefficient format. `intel_casf_enable()` loads LUT/coefs, writes `SHARPNESS_CTL`, and calls `skl_scaler_setup_casf()`. `intel_casf_update_strength()` updates runtime strength and rewrites scaler window size to trigger hardware consumption.
- Dependencies/integration: tightly coupled to pipe scaler 1 (`SKL_PS_*`, `GLK_PS_COEF_*`) and explicitly assumes the second scaler is used for CASF. Uses `intel_de_{read,write,rmw}`, `intel_crtc_state`, and scaler data types from `skl_scaler.h`.
- Risks: CASF is mutually exclusive with pipe scaling and unsupported with joiner pipes. `intel_casf_write_coeff()` warns if scaler id is not `1`, so routing/resource allocation must be correct elsewhere. Coefficient generation uses integer normalization, so precision loss is deliberate.
- Study notes: `intel_casf_compute_config()` is the main policy entry point; `intel_casf_scaler_compute_config()` and `intel_casf_write_coeff()` explain how CASF reuses scaler hardware.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_casf.h`
- Purpose: declares the CASF configuration, state-readout, and programming API.
- Important symbols: `intel_casf_compute_config()`, `intel_casf_enable()`, `intel_casf_disable()`, `intel_casf_update_strength()`, `intel_casf_sharpness_get_config()`, `intel_casf_needs_scaler()`, and `intel_casf_scaler_compute_config()`.
- Integration role: lets the CRTC/scaler pipeline decide whether CASF consumes scaler resources and when hardware state must be programmed or read back.
- Study notes: the header shows CASF is driven entirely through `intel_crtc_state`; no separate global object exists here.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_casf_regs.h`
- Purpose: register definitions for the CASF block.
- Important symbols/configuration: `SHARPNESS_CTL(pipe)` with `FILTER_EN`, `FILTER_STRENGTH_MASK`, and `FILTER_SIZE_MASK`; LUT ports `SHRPLUT_INDEX(pipe)` / `SHRPLUT_DATA(pipe)` with auto-increment support.
- Integration role: used by `intel_casf.c` to load the sharpening LUT, program filter size/strength, and address per-pipe hardware instances.
- Risks/study notes: only pipes A/B MMIO bases are defined here via `_MMIO_PIPE`; behavior for additional pipe generations is abstracted by the macro layer, not by this file itself.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cdclk.c`
- Purpose: full CDCLK/RAWCLK management for i915 across many generations. It reads current clocking, computes required logical/actual CDCLK for a display state, performs hardware transitions, notifies power controller/PCODE when needed, and exposes debug/readout helpers.
- Important state/symbols: `struct intel_cdclk_state` is the global atomic CDCLK object with `logical` vs `actual` `intel_cdclk_config`, per-pipe minimums, `enabled_pipes`, `active_pipes`, `pipe`, `force_min_cdclk`, and `disable_pipes`. `struct intel_cdclk_funcs` abstracts platform-specific get/set/calc operations. Large `*_cdclk_table[]` tables encode valid frequencies, refclks, PLL ratios, and squash waveforms for newer platforms.
- Core logic: `intel_init_cdclk_hooks()` picks platform ops and tables. `intel_cdclk_atomic_check()` aggregates CRTC/dbuf minimum requirements, then `intel_modeset_calc_cdclk()` determines the new logical/actual state and whether the transition can use crawl, squash, CD2X update, or requires all pipes off. `intel_set_cdclk_pre_plane_update()` / `intel_set_cdclk_post_plane_update()` push the transition in the proper phase. `intel_update_cdclk()`, `intel_read_rawclk()`, and debugfs functions provide hardware readout.
- Dependencies/integration: deeply integrated with atomic modesetting, DBUF bandwidth (`intel_dbuf_bw_*`), PSR/audio/power/AUX locking, DPLL/PCODE/MMIO helpers, and per-CRTC min-CDCLK contributors such as bandwidth, FBC, IPS, audio, DSI, planes, and DSC. DG2-specific PCODE notifications are handled by `intel_cdclk_pcode_pre_notify()` / `post_notify()`.
- Risks: this is highly platform-fragmented code with many legacy paths and hardware workarounds. Several sanitize paths intentionally mark PLL state as unknown (`vco = ~0`) to force a safe full reprogram. Some transitions depend on exact invariants such as unchanged divider/refclk; midpoint crawl+squash logic explicitly bails if the divider would change. Incorrect serialization would be severe because CDCLK is a global hardware resource affecting multiple blocks.
- Study notes: start with `intel_cdclk_atomic_check()`, `intel_modeset_calc_cdclk()`, `bxt_set_cdclk()` / `skl_set_cdclk()`, then inspect `intel_init_cdclk_hooks()` to map a platform to its implementation. The split between `logical` and `actual` matters when no pipes are active. The long tables are not data-only trivia; they define the legal operating points and squash waveforms.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cdclk.h`
- Purpose: public interface and shared types for CDCLK management.
- Important symbols: `struct intel_cdclk_config`, atomic accessors `intel_atomic_get_cdclk_state()` / old/new macros, lifecycle hooks `intel_cdclk_init_hw()`, `intel_cdclk_uninit_hw()`, `intel_cdclk_init()`, validation/programming hooks `intel_cdclk_atomic_check()`, `intel_set_cdclk_pre_plane_update()`, `intel_set_cdclk_post_plane_update()`, and helper queries like `intel_cdclk_logical()`, `intel_cdclk_actual()`, `intel_cdclk_pmdemand_needs_update()`.
- Integration role: this header is the contract between CDCLK core logic and the wider display pipeline, especially atomic check, PM-demand, DBUF coordination, and prefill calculations.
- Risks/study notes: `joined_mbus` is explicitly valid only on Xe2LPD+, so callers must not generalize it. The old/new-state macros assume the caller is operating inside an `intel_atomic_state` context.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cmtg.c`
- Purpose: sanitizes inherited CMTG (Common Primary Timing Generator) hardware state. The driver does not manage CMTG for runtime use yet; it only detects and disables it when safe.
- Important symbols/configuration: local `struct intel_cmtg_config` tracks whether CMTG A/B are enabled and whether transcoders A/B are in secondary mode. `intel_cmtg_has_cmtg_b()` gates the second generator to Xe2_LPD+, and `intel_cmtg_has_clock_sel()` gates clock-select programming to display version 14+.
- Core logic: `intel_cmtg_get_config()` reads `TRANS_CMTG_CTL_{A,B}` and `TRANS_DDI_FUNC_CTL2()` secondary-mode bits. `intel_cmtg_disable_requires_modeset()` refuses disable on older platforms if a transcoder is secondary. `intel_cmtg_sanitize()` reads, logs, and disables only when the sequence is safe without a modeset.
- Dependencies/integration: depends on display power gating (`with_intel_display_power_if_enabled`), transcoder availability macros, MMIO helpers, and display feature checks like `HAS_CMTG()` / `HAS_TRANSCODER()`.
- Risks: the file explicitly documents an unsupported case: if disabling CMTG would require a modeset, the driver currently leaves the inherited state alone. That means sanitize is intentionally incomplete until proper state tracking and sequencing are added.
- Study notes: this file is narrowly scoped. The interesting part is not runtime orchestration but the conservative sanitize policy and the early-call requirement before PLL shutdown.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cmtg.h`
- Purpose: minimal public declaration for CMTG sanitization.
- Important symbols: `intel_cmtg_sanitize(struct intel_display *display)`.
- Integration role: intended for display init/sanitize flow; no runtime state or atomic API is exposed here.
- Study notes: the tiny surface area matches the implementation’s current “sanitize only” scope.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cmtg_regs.h`
- Purpose: MMIO register definitions for CMTG control and clock selection.
- Important symbols/configuration: `CMTG_CLK_SEL` with separate disable masks for A/B, `TRANS_CMTG_CTL_A`, `TRANS_CMTG_CTL_B`, and `CMTG_ENABLE`.
- Integration role: used by `intel_cmtg.c` to identify whether CMTG instances are active and to disconnect/disable them during sanitize.
- Risks/study notes: this file only models the subset of register bits needed for disable flow; it is not a complete programming interface for CMTG operation.
