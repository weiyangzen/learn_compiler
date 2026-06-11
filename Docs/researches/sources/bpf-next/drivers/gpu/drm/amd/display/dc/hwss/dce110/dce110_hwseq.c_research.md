# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce110/dce110_hwseq.c

Source group: `group-001426-2e9302b25a1e`
Grouped report: `Docs/researches/groups/group-001426-2e9302b25a1e_research.md`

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
