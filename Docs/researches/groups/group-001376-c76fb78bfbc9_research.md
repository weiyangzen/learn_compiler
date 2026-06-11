## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_mst_types.c`
- Purpose: AMD DisplayPort MST glue for DRM connector/encoder lifecycle, AUX transfers, EDID/sink discovery, sideband IRQ handling, and MST-specific DSC bandwidth allocation/validation.
- Important symbols/config: `dm_dp_aux_transfer()` maps DRM AUX/I2C-over-AUX to DC `dc_link_aux_transfer_raw()`, including the `aux_hpd_discon_quirk` workaround; connector hooks are `dm_dp_mst_connector_funcs` and `dm_dp_mst_connector_helper_funcs`; DSC logic is mostly gated by `CONFIG_DRM_AMD_DC_FP`; `PEAK_FACTOR_X1000`, PBN/FEC helpers, and `dsc_mst_fairness_params` drive MST DSC fairness.
- Dependencies/integration: Sits between DRM MST helpers (`drm_dp_mst_*`, atomic time slots, EDID helpers) and DC sink/link objects (`dc_link_add/remove_remote_sink`, DSC parsing/config, bandwidth queries). It also touches HDCP state restoration, FreeSync caps, debugfs, and DPCD capability probing.
- Risks/study notes: High statefulness and reference-count sensitivity around `dc_sink`, `drm_edid`, and MST port lifetime; DPCD/quirk-heavy code paths depend on specific branch vendors and topology depth; DSC fairness mutates atomic MST slot allocations iteratively and is a good place to study bandwidth/payload failures; `pre_validate_dsc()` clones `dc_state` streams and toggles `mode_changed`, so mismatched ownership or partial cloning would be fragile.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_mst_types.h`
- Purpose: Public MST/DSC interface for the AMD DM layer.
- Important symbols/config: Branch/vendor constants (`DP_BRANCH_DEVICE_ID_90CC24`, Synaptics vendor-space offsets/macros), FEC overhead multipliers, `enum mst_msg_ready_type`, and `struct dsc_mst_fairness_vars`.
- Dependencies/integration: Declares entry points consumed by other DM code for connector init, fake MST encoders, sideband event handling, MST DSC computation, pre-validation, and per-port mode support checks.
- Risks/study notes: Header exposes vendor-specific detection macros that assume byte layout in DPCD vendor data; fairness state struct is intentionally small, so most DSC context remains implicit in caller-owned stream/connector state.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.c`
- Purpose: Plane-format/modifier enumeration, framebuffer pin/unpin, DC plane buffer/scaling setup, atomic validation, cursor fast paths, and plane property/state management.
- Important symbols/config: Format lists (`rgb_formats`, `overlay_formats`, `video_formats`, `cursor_formats`); modifier builders per ASIC family (`amdgpu_dm_plane_add_gfx9/10/11/12_modifiers()`); buffer attribute fill path `amdgpu_dm_plane_fill_plane_buffer_attributes()`; atomic helpers `amdgpu_dm_plane_atomic_check()` and async cursor/overlay checks; color management splits on `AMD_PRIVATE_COLOR`.
- Dependencies/integration: Bridges DRM plane state and framebuffer/modifier semantics to DC plane state (`dc_tiling_info`, `dc_plane_dcc_param`, `dc_scaling_info`, `dc_validate_plane()`), and relies heavily on amdgpu BO pinning/GART allocation and ASIC family/IP version checks.
- Risks/study notes: Modifier/DCC validation is highly ASIC-specific and easy to regress; framebuffer prepare/cleanup owns BO pinning lifetime and must match async update behavior; scaling code includes known hardware workaround for non-zero NV12 source offsets on DCN1.x; `format_mod_supported()` encodes policy not directly derived from hardware caps, so userspace-visible behavior can drift from DC support.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.h`
- Purpose: External declarations for plane helpers used across DM.
- Important symbols/config: Exposes cursor positioning/update, scaling fill/check helpers, plane buffer attribute fill, plane init, format lookup, blending extraction, and video-format predicate.
- Dependencies/integration: Pulls in `dc.h`, so it is the DM-to-DC surface for plane-related state conversion.
- Risks/study notes: API exposes low-level DC structs directly, which keeps call sites efficient but couples consumers tightly to DC internals and to the lifetime rules of `dc_plane_state` members.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_pp_smu.c`
- Purpose: Adapter layer from DC/DM display power requirements to amdgpu PM/SMU/DPM APIs.
- Important symbols/config: `dm_pp_apply_display_requirements()` populates `adev->pm.pm_display_cfg`; clock type conversion helpers (`dc_to_pp_clock_type()`, `pp_to_dc_powerlevel_state()`); clock query wrappers with fallback defaults; per-generation SMU vtables assembled by `dm_pp_get_funcs()`.
- Dependencies/integration: Connects DC context to amdgpu power-management entry points such as `amdgpu_dpm_get_clock_by_type*`, watermark programming, display clock voltage requests, and active display count updates.
- Risks/study notes: Many APIs silently treat `-EOPNOTSUPP` as non-fatal; unit conversions are mixed between 10 kHz, kHz, and MHz; functionality is split by `dce_version` into RV/NV/RN function tables, so feature availability is generation-dependent and sparse.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_psr.c`
- Purpose: eDP Panel Self Refresh capability detection, setup, enable/disable, and wait-for-exit helpers.
- Important symbols/config: `link_supports_psrsu()` checks DMUB, DCN version, DPCD ALPM/PSR-SU caps, and debug mask; `amdgpu_dm_set_psr_caps()` chooses `DC_PSR_VERSION_1` vs `DC_PSR_VERSION_SU_1`; `amdgpu_dm_psr_enable()` programs static-screen triggers and power optimizations.
- Dependencies/integration: Consumes DPCD/link capability fields, DC PSR setup/state APIs, and power helper calculations (`mod_power_calc_psr_configs()`).
- Risks/study notes: PSR-SU is explicitly disabled at the end of capability probing despite earlier checks, so current behavior is intentionally conservative; eDP panel instance 1 is hard-disabled; wait loop in `amdgpu_dm_psr_wait_disable()` busy-waits up to ~500 ms.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_psr.h`
- Purpose: Public PSR interface for DM.
- Important symbols/config: `AMDGPU_DM_PSR_ENTRY_DELAY` and the small set of capability/setup/enable/disable/status prototypes.
- Dependencies/integration: Included by DM components needing to gate PSR around display updates or modesets.
- Risks/study notes: Header is straightforward; behavior complexity lives in the `.c` file and in DC power/link services.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_quirks.c`
- Purpose: DMI-based machine quirks for AMD DM.
- Important symbols/config: `struct amdgpu_dm_quirks`, static `quirk_entries`, callback-driven `dmi_quirk_table`, and `retrieve_dmi_info()` that maps matched quirks onto `amdgpu_display_manager`.
- Dependencies/integration: Uses Linux DMI matching and sets DM flags consumed elsewhere, notably `aux_hpd_discon_quirk` used by MST AUX transfer and `edp0_on_dp1_quirk`.
- Risks/study notes: Global `quirk_entries` is process-wide mutable state, not per-device; table is fixed and comment already calls out need for a more dynamic mechanism; callbacks only ever set bits, so repeated probing is monotonic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_replay.c`
- Purpose: eDP Replay capability detection, configuration, and activation helpers.
- Important symbols/config: `amdgpu_dm_link_supports_replay()` checks FreeSync, VSDB replay mode, eDP rev, ALPM, Adaptive-Sync SDP, and panel deviation caps; `amdgpu_dm_set_replay_caps()` gates on embedded signal, panel policy, and DMUB feature capability; `amdgpu_dm_link_setup_replay()` fills replay enable options.
- Dependencies/integration: Works through `dc_link`, connector state, DMUB feature caps, and `link_srv` callbacks such as `dp_setup_replay()` and `edp_set_replay_allow_active()`.
- Risks/study notes: Replay support is policy-heavy and depends on multiple independent caps all being present; setup writes into `link->replay_settings.config` and assumes later DC/link-service consumers honor those fields; enable path rejects connectors marked `disallow_edp_enter_replay`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_replay.h`
- Purpose: Public Replay interface and mode-option bits.
- Important symbols/config: `enum replay_enable_option` exposes bitmask values for static-screen, video, general UI, and coasting modes; function prototypes cover capability checks and runtime enable/disable.
- Dependencies/integration: Shared header for DM replay orchestration.
- Risks/study notes: Prototype `amdgpu_dm_replay_enable(struct dc_stream_state *stream, bool enable)` names the second argument `enable`, while implementation uses it as `wait`; type matches, but the semantic name mismatch is a maintenance hazard.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_services.c`
- Purpose: Minimal DM service stubs for timing/perf tracing and SMU trace hooks.
- Important symbols/config: `dm_get_elapse_time_in_ns()` is a raw timestamp delta; `dm_perf_trace_timestamp()` emits the `trace_amdgpu_dc_performance` event; `dm_trace_smu_enter/exit()` are empty.
- Dependencies/integration: Hooks into tracepoints defined elsewhere and likely satisfies DM service callbacks expected by DC code.
- Risks/study notes: SMU trace hooks are no-ops in this subset, so any caller expecting instrumentation gets none; the file is intentionally thin and mostly glue.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_trace.h`
- Purpose: Tracepoint definitions for DM/DC register access, atomic state transitions, plane state, clocks, brightness, FPU entry/exit, ISM events, and more.
- Important symbols/config: `TRACE_SYSTEM amdgpu_dm`; event classes like `amdgpu_dc_reg_template` and `amdgpu_dm_plane_state_template`; concrete events for connector/crtc/plane atomic checks, cursor updates, DC pipe state, clock states, brightness, and ISM.
- Dependencies/integration: Consumed by runtime tracing macros (`trace_amdgpu_*`, `TRACE_DCN_FPU`) across DM/DC; includes DRM object types and DC core types in the event ABI.
- Risks/study notes: Trace definitions are effectively ABI for tooling and debugging; visible issues include `disp_dpp_voltage_level_khz` being printed but not assigned in `amdgpu_dm_dc_clocks_state`, and `vready_offset` being assigned from `vupdate_offset` in `dcn_optc_lock_unlock_state`, both of which can skew diagnostics.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_wb.c`
- Purpose: DRM writeback connector support for AMD DM, including mode exposure and writeback job BO pinning.
- Important symbols/config: Supported format list is only `DRM_FORMAT_XRGB2101010`; encoder atomic check validates writeback FB size/format against CRTC mode; prepare/cleanup helpers mirror framebuffer BO reserve/pin/unpin logic.
- Dependencies/integration: Uses DRM writeback connector APIs, amdgpu BO management, and maps a writeback connector to a `dc_link` by link index.
- Risks/study notes: Format support is intentionally narrow; prepare/cleanup must be balanced exactly like scanout plane code; mode list is a fixed max resolution rather than queried from hardware capability.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_wb.h`
- Purpose: Public init prototype for the DM writeback connector.
- Important symbols/config: Only exports `amdgpu_dm_wb_connector_init()`.
- Dependencies/integration: Depends on DRM writeback types and DM connector/container types.
- Risks/study notes: Header is tiny; real behavior and limits are entirely in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/dc_fpu.c`
- Purpose: Centralized FPU protection nesting for DC code using floating-point operations in kernel context.
- Important symbols/config: Per-CPU `fpu_recursion_depth`; `dc_assert_fp_enabled()`, `dc_is_fp_enabled()`, `dc_fpu_begin()`, `dc_fpu_end()`; begin/end emit `TRACE_DCN_FPU`.
- Dependencies/integration: Wraps `kernel_fpu_begin/end()`, enforces `in_task()` and disables preemption across protected regions.
- Risks/study notes: Correct nesting is critical; negative depth is only warned after decrement, so mismatched begin/end can corrupt protection state; this file is the backing implementation for the macros in `dc_fpu.h`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/dc_fpu.h`
- Purpose: Public macros and declarations for FPU-protected DC sections.
- Important symbols/config: `DC_FP_START()`, `DC_FP_END()`, and `DC_RUN_WITH_PREEMPTION_ENABLED(code)`; macros are disabled with `BUILD_BUG()` when `_LINUX_FPU_COMPILATION_UNIT` is set.
- Dependencies/integration: Lets most DC code use traced, nest-aware FPU guards without calling low-level helpers directly; `CONFIG_DRM_AMD_DC_FP` controls whether preemption-temporary-unlock logic is active.
- Risks/study notes: Macro-based API is easy to use incorrectly around early returns; the compilation-unit guard prevents recursion into the implementation file itself.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/Makefile`
- Purpose: Build manifest for the Display Core component and its sub-libraries.
- Important symbols/config: `DC_LIBS` assembles core blocks and conditionally adds DCN/DML/SSPL pieces under `CONFIG_DRM_AMD_DC_FP`; `AMD_DC` expands sub-Makefiles; `FILES` lists top-level `dc/*.o` objects.
- Dependencies/integration: Controls which display core generations and helper libraries are compiled into `AMD_DISPLAY_FILES`.
- Risks/study notes: `CONFIG_DRM_AMD_DC_FP` is a major build gate, affecting both algorithm libraries and feature availability; object lists are split between subdirectories and top-level files, so missing a sub-Makefile update can silently omit code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/Makefile`
- Purpose: Build manifest for the `dc/basics` utility layer.
- Important symbols/config: `BASICS` includes fixed-point/math/common support objects such as `fixpt31_32.o`, `custom_float.o`, and `bw_fixed.o`.
- Dependencies/integration: Appends these objects to `AMD_DISPLAY_FILES` via `AMD_DAL_BASICS`; this is foundational code used by higher DC subsystems.
- Risks/study notes: Small but central build list; adding new low-level math helpers requires wiring them here or they never enter the display build.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/bw_fixed.c`
- Purpose: Fixed-point bandwidth arithmetic helpers using an internal `struct bw_fixed` representation.
- Important symbols/config: Integer/fraction conversion (`bw_int_to_fixed_nonconst()`, `bw_frc_to_fixed()`), rounding helpers (`bw_floor2()`, `bw_ceil2()`), and multiply (`bw_mul()`); relies on constants/macros such as `BW_FIXED_BITS_PER_FRACTIONAL_PART`, `BW_FIXED_MAX_I32`, and `BW_FIXED_GET_INTEGER_PART`.
- Dependencies/integration: Includes `dm_services.h` for `ASSERT` and `bw_fixed.h` for type/layout macros; intended for DC bandwidth and resource calculations where floating point is avoided.
- Risks/study notes: Arithmetic is overflow-sensitive and guarded mainly by `ASSERT`; sign handling is explicit and fractional multiply rounds using a half-up test; only part of the numeric API is visible here, so study alongside `bw_fixed.h` and callers before changing semantics.
