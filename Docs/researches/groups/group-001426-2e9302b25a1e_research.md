## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce110/dce110_hwseq.c`
- Purpose: primary DCE11 hardware sequencer implementation for AMD DC. It wires high-level display state transitions into register/BIOs operations for pipes, timing generators, encoders, audio, eDP power/backlight, bandwidth marks, FBC, cursor, transfer functions, and boot/accelerated-mode bring-up.
- Important symbols/config:
  - `dce110_funcs` and `dce110_private_funcs` are the core vtable exports installed by `dce110_hw_sequencer_construct()`.
  - Power/timing constants: `PANEL_POWER_UP_TIMEOUT`, `PANEL_POWER_DOWN_TIMEOUT`, `HPD_CHECK_INTERVAL`, `OLED_POST_T7_DELAY`, `OLED_PRE_T11_DELAY`, watermark caps `MAX_WATERMARK`/`SAFE_NBP_MARK`.
  - Register helpers/macros: `HW_REG_CRTC`, `REG`, `FN`, `reg_offsets[]`; `dce110_init_pte()` programs DVMM PTE request behavior after power-gating transitions.
  - Color/gamma path: `dce110_set_input_transfer_func()`, `dce110_set_output_transfer_func()`, `dce110_translate_regamma_to_hw_format()`, `convert_to_custom_float()`.
  - Stream/link control: `dce110_enable_stream()`, `dce110_disable_stream()`, `dce110_blank_stream()`, `dce110_unblank_stream()`, `dce110_enable_dp_link_output()`, `dce110_disable_link_output()`.
- Dependencies/integration:
  - Heavy dependence on subsystem function tables: `timing_generator`, `stream_encoder`, `link_encoder`, `mem_input`, `transform`, `opp`, `ipp`, `audio`, `dccg`, `clk_mgr`, `abm`, `panel_cntl`, `dmcu`, BIOS hooks in `dc_bios`, and service layer `link_srv`.
  - Uses shared helpers from older/newer generations (`dce_hwseq`, `dce100_hwseq`, `dcn10_hwseq`) and core state objects like `dc_state`, `pipe_ctx`, `dc_stream_state`, `dc_plane_state`.
  - Integration role is central: `apply_ctx_to_hw()` and `apply_single_controller_ctx_to_hw()` are the commit path that bind resource allocation/state calculation to actual hardware programming.
- Risks/edge cases visible in code:
  - Several generation/workaround branches are mixed in one file (`DCN3.1 FPGA`, `128b/132b`, DMUB command-table paths), which increases cross-generation fragility.
  - `enable_display_pipe_clock_gating()` is a stub `/*TODO*/`; callers assume it exists.
  - Some logic relies on BIOS side effects being corrected afterward, e.g. resetting `CRTC_MASTER_UPDATE_MODE` after `enable_disp_power_gating()`.
  - Regamma conversion is subtle and mutates monotonicity by clamping `rgb_plus_1` upward; bugs here would show as banding or incorrect PQ behavior.
  - eDP sequencing has many timing patches (`extra_t3_ms`, `extra_t12_ms`, `extra_post_t7_ms`, `extra_pre_t11_ms`) and optional skips (`edp_no_power_sequencing`, `skip_implict_edp_power_control`), so power/backlight ordering is easy to regress.
- Study notes:
  - Read this file as layered responsibilities: boot/power-down, state-commit, per-stream programming, per-plane/front-end programming, then special subsystems like eDP/audio/FBC.
  - `apply_ctx_to_hw()` is the best entry point for commit sequencing; `dce110_apply_ctx_for_surface()` is the front-end/plane programming path.
  - Compare this file with `dce60/dce80/dce112/dce120` to see what later/earlier ASICs override versus inherit.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce110/dce110_hwseq.h`
- Purpose: public declaration surface for the DCE11 hardware sequencer implementation.
- Important symbols:
  - Constructor: `dce110_hw_sequencer_construct(struct dc *dc)`.
  - Commit/control entry points: `dce110_apply_ctx_to_hw()`, `dce110_apply_single_controller_ctx_to_hw()`, stream/audio blank/unblank helpers, eDP power/backlight helpers, bandwidth helpers.
  - Utility exports reused by variants: `build_audio_output()`, `translate_to_dto_source()`, `populate_audio_dp_link_info()`, `enable_fbc()`.
- Dependencies/integration:
  - Includes `core_types.h` and `hw_sequencer_private.h`, so this header exposes interfaces in terms of DC core structs rather than standalone types.
  - Downstream variants (`dce112`, `dce120`, `dce60`, `dce80`) include this header to inherit or reuse DCE11 behavior.
- Risks:
  - The header exposes many concrete helper functions, not just the constructor, so other generations can become tightly coupled to DCE11 internals.
  - No comments document which APIs are variant hooks versus generic helpers.
- Study notes:
  - This file is the map of which parts of `dce110_hwseq.c` are meant to be reused externally.
  - Cross-check declarations here against the function table in `dce110_hwseq.c` to distinguish direct-call utilities from vtable-installed behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce112/dce112_hwseq.c`
- Purpose: thin DCE11.2 specialization layer over DCE11 hardware sequencing.
- Important symbols/config:
  - `reg_offsets[]`/`HW_REG_CRTC()` adapt CRTC register indexing for DCE11.2’s six controllers.
  - `dce112_init_pte()` programs `DVMM_PTE_REQ` chunking, similar to DCE11 but without the `UNP_DVMM_PTE_CONTROL` writes.
  - `dce112_enable_display_power_gating()` overrides only the power-gating implementation, including post-BIOS reset of `CRTC_MASTER_UPDATE_MODE`.
  - `dce112_hw_sequencer_construct()` calls `dce110_hw_sequencer_construct()` then swaps one function pointer.
- Dependencies/integration:
  - Relies almost entirely on DCE11 code; only power gating is variant-specific.
  - Uses DCE11.2 register headers `dce_11_2_d.h` and `dce_11_2_sh_mask.h`.
- Risks:
  - Assumes “all registers used by dce11.2 match those in dce11 in offset and structure” except for the overridden power-gating path; if that assumption drifts, inherited logic could silently misprogram hardware.
  - The power-gating function always resets master update mode for any controller, unlike DCE11’s underlay/controller guard logic.
- Study notes:
  - This file is a good example of the inheritance model in this subsystem: construct from DCE11, then patch only the divergent hook.
  - Compare `dce112_init_pte()` with `dce110_init_pte()` to see what was simplified between variants.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce112/dce112_hwseq.h`
- Purpose: minimal header exposing the DCE11.2 sequencer constructor.
- Important symbols:
  - `dce112_hw_sequencer_construct(struct dc *dc)`.
- Dependencies/integration:
  - Includes `core_types.h` and `hw_sequencer_private.h`; intended for variant construction, not for broad helper reuse.
- Risks:
  - No variant-specific helper declarations, so all behavior beyond construction is implicitly inherited from DCE11.
- Study notes:
  - Treat this as a marker that DCE11.2 is not a standalone implementation, just a constructor override layer.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.c`
- Purpose: DCE12 specialization layer; mostly inherits DCE11 sequencing but overrides bring-up-sensitive power gating and adds DCHUB/xGMI helpers.
- Important symbols/config:
  - `dce120_enable_display_power_gating()` is effectively disabled for bring-up and always returns `false`; the real implementation is kept under `#if 0`.
  - `dce120_update_dchub()` programs `DCHUB_FB_LOCATION` and AGP registers for `FRAME_BUFFER_MODE_ZFB_ONLY`, `MIXED_ZFB_AND_LOCAL`, and `LOCAL_ONLY`.
  - `dce121_xgmi_enabled()` reads `MC_VM_XGMI_LFB_CNTL.PF_MAX_REGION` to detect xGMI enablement.
  - `dce120_hw_sequencer_construct()` inherits DCE11, then overrides power gating, `update_dchub`, and `clear_surface_dcc_and_tiling`.
- Dependencies/integration:
  - Uses SOC15/Vega register definitions and `reg_helper.h` macros (`REG_UPDATE`, `REG_GET`), unlike older pure-DCE variants.
  - Still depends on DCE11 for nearly all commit/stream/plane logic.
- Risks:
  - Disabled power gating is a notable behavior difference; callers expecting normal power-gating success semantics may see variant-specific behavior.
  - Large chunks of prior implementation are left commented out, suggesting incomplete or intentionally bypassed support.
  - `dce120_update_dchub()` trusts firmware-set FB location in two modes and only mutates AGP windows; correctness depends on prior VBIOS initialization.
- Study notes:
  - Focus on DCHUB init and power-gating divergence; almost everything else is inherited.
  - `dce121_xgmi_enabled()` is the only obviously binary-tooling/ABI-relevant hardware capability probe in this file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.h`
- Purpose: constructor/probe declarations for DCE12 hardware sequencing.
- Important symbols:
  - `bool dce121_xgmi_enabled(struct dce_hwseq *hws);`
  - `void dce120_hw_sequencer_construct(struct dc *dc);`
- Dependencies/integration:
  - Exposes a hardware capability check (`xgmi`) in addition to constructor wiring.
- Risks:
  - Header guard comment ends with `__DC_HWSS_DCE112_H__`, which is likely a copy/paste typo, though the actual macro name is `__DC_HWSS_DCE120_H__`.
- Study notes:
  - Small header; the extra exported symbol shows DCE12 adds one reusable hardware query beyond simple construction.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce60/dce60_hwseq.c`
- Purpose: DCE6 backport/specialization that reuses DCE11 sequencing where possible but replaces front-end and FBC behavior to match older hardware without blender/bottom-pipe semantics.
- Important symbols/config:
  - `dce60_should_enable_fbc()` / `dce60_enable_fbc()` replicate FBC gating logic with simpler conditions than DCE11.
  - Front-end overrides: `dce60_set_default_colors()`, `dce60_program_surface_visibility()`, `dce60_program_scaler()`, `dce60_program_front_end_for_pipe()`, `dce60_apply_ctx_for_surface()`.
  - Constructor overrides:
    - `enable_display_power_gating = dce100_enable_display_power_gating`
    - `apply_ctx_for_surface = dce60_apply_ctx_for_surface`
    - `cursor_lock`/`pipe_control_lock = dce60_pipe_control_lock`
    - bandwidth and DCC reset helpers from DCE100.
- Dependencies/integration:
  - Mixes DCE11 base sequencing with DCE100 helpers and DCE6-specific register headers.
  - Integration difference is mostly in plane/front-end programming, not global state commit.
- Risks:
  - Explicitly assumes “DCE6 has no bottom_pipe and no Blender HW”; any accidental reuse of newer multi-pipe assumptions would be wrong here.
  - Duplicates chunks of DCE11 front-end programming; maintenance drift between variants is likely.
  - `DC_LOGGER_INIT()` is defined empty in this file, which is a local compatibility shortcut rather than standard logging setup.
- Study notes:
  - Compare `dce60_program_surface_visibility()` with DCE11’s version to understand the hardware model difference.
  - This file is useful for spotting which display pipeline features first appear after DCE6.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce60/dce60_hwseq.h`
- Purpose: minimal constructor declaration for DCE6 hardware sequencing.
- Important symbols:
  - `dce60_hw_sequencer_construct(struct dc *dc)`.
- Dependencies/integration:
  - Simple include wrapper around core/private sequencer types.
- Risks:
  - No explicit declaration of the DCE6-only front-end/FBC helpers; they remain internal to the `.c` file.
- Study notes:
  - Like other small variant headers, this signals that most behavior is inherited or hidden behind constructor-installed vtables.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce80/dce80_hwseq.c`
- Purpose: very thin DCE8 specialization layer that reuses DCE11 sequencing and swaps a few helper hooks back to DCE100-era implementations.
- Important symbols/config:
  - `dce80_hw_sequencer_construct()` is the only function.
  - Overrides:
    - `enable_display_power_gating = dce100_enable_display_power_gating`
    - `pipe_control_lock = dce_pipe_control_lock`
    - `prepare_bandwidth = dce100_prepare_bandwidth`
    - `optimize_bandwidth = dce100_optimize_bandwidth`
    - `clear_surface_dcc_and_tiling = dce100_reset_surface_dcc_and_tiling`
- Dependencies/integration:
  - Depends directly on DCE11 constructor plus DCE100 helper functions and DCE8 register headers.
  - This file’s role is mostly vtable composition rather than new logic.
- Risks:
  - No DCE8-specific behavioral comments beyond constructor composition, so correctness rests on inherited DCE11 behavior being sufficiently compatible.
- Study notes:
  - This is the simplest variant in the set; use it as a reference for the “inherit and patch hooks” pattern.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce80/dce80_hwseq.h`
- Purpose: minimal header for constructing the DCE8 hardware sequencer.
- Important symbols:
  - `dce80_hw_sequencer_construct(struct dc *dc)`.
- Dependencies/integration:
  - Same pattern as other variant headers: includes only core/private sequencer types and exports the constructor.
- Risks:
  - None visible beyond the general reliance on inherited implementation.
- Study notes:
  - Together with `dce80_hwseq.c`, this confirms DCE8 is represented as configuration of shared sequencer logic, not an independent implementation.
