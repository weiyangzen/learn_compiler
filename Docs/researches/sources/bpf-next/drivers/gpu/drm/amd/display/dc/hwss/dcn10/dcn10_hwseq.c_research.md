# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_hwseq.c

Source group: `group-001427-4d7bc205f01c`
Grouped report: `Docs/researches/groups/group-001427-4d7bc205f01c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_hwseq.c`
- Purpose: DCN1 hardware-sequencing implementation for AMD display pipes. This file drives bring-up/teardown of timing generators, HUBP/DPP/MPCC programming, plane updates, power gating, bandwidth/watermark sequencing, logging, stereo/cursor/HDR handling, and several ASIC workarounds.
- Important symbols/configuration:
  - Timing/update control: `dcn10_enable_stream_timing`, `dcn10_program_pipe`, `dcn10_wait_for_pipe_update_if_needed`, `dcn10_set_wait_for_update_needed_for_pipe`, `dcn10_wait_for_pending_cleared`.
  - Plane/pipeline control: `dcn10_enable_plane`, `dcn10_disable_plane`, `dcn10_plane_atomic_disconnect`, `dcn10_plane_atomic_power_down`, `dcn10_update_dchubp_dpp`, `dcn10_update_mpcc`.
  - Init/reset/power: `dcn10_init_hw`, `dcn10_init_pipes`, `dcn10_bios_golden_init`, `dcn10_power_down_on_boot`, `dcn10_dpp_pg_control`, `dcn10_hubp_pg_control`, `dcn10_enable_power_gating_plane`.
  - Color/gamma/cursor: `dcn10_set_input_transfer_func`, `dcn10_set_output_transfer_func`, `dcn10_program_output_csc`, `dcn10_program_gamut_remap`, `dcn10_set_hdr_multiplier`, `dcn10_set_cursor_position`.
  - Sync/debug helpers: `dcn10_enable_timing_synchronization`, `dcn10_enable_vblanks_synchronization`, `dcn10_log_hw_state`, `dcn10_verify_allow_pstate_change_high`.
  - Hard-coded knobs include `GAMMA_HW_POINTS_NUM`, `PGFSM_POWER_ON/OFF`, fixed timing thresholds like `200` us for surface-only update deferral and `70` us for cursor-vupdate keepout.
- Dependencies:
  - Relies heavily on abstract block vtables: `timing_generator`, `hubp`, `dpp`, `opp`, `mpc`, `hubbub`, `dccg`, `clk_mgr`, `stream_encoder`, `link_encoder`, BIOS hooks, and DMUB services.
  - Uses register macros (`REG_UPDATE`, `REG_WAIT`, `REG_GET`, `REG_WRITE`) and many DC core helpers (`color_space_to_black_color`, `cm_helper_translate_curve_*`, `set_drr_and_clear_adjust_pending`, `resource_can_pipe_disable_cursor`, `dc_state_get_pipe_subvp_type`).
  - Pulls in cross-generation behavior from DCE (`dce110_*`-style helpers are wired elsewhere) and newer constructs like DMUB inbox locks and HPO DP state logging.
- Integration role: This is the concrete DCN1 backend behind `dc->hwss` and `dc->hwseq->funcs`. Higher-level atomic apply code delegates here to convert validated `dc_state`/`pipe_ctx` state into ordered register programming and block power transitions.
- Risks:
  - Sequencing is fragile: many operations depend on top-pipe-only handling, pending flip state, vupdate windows, and OTG/MPCC double-buffer semantics.
  - Power-gating and workarounds are register- and ASIC-specific; mistakes can strand front-end blocks or break stutter/self-refresh behavior.
  - Several helpers mutate plane state temporarily (`patch_address_for_sbs_tb_stereo`) or assume fixed resource mapping (`mpcc_id = hubp->inst`), so reuse requires care.
  - Assertions/debugger breaks indicate paths considered impossible but still present in production code paths if state modeling drifts.
- Study notes:
  - Read this as a state-machine/orchestration file, not an algorithmic one: first map the pipe lifecycle (`init_hw` -> `init_pipes` -> `enable_stream_timing` -> `program_pipe` -> disable/reset).
  - Track “top pipe” vs split/MPO/ODM pipes; much of the control flow exists to avoid duplicate programming.
  - The logging functions are useful for understanding what hardware state the authors consider essential: HUBBUB/HUBP/RQ/DLG/TTU/DPP/MPC/OTG/DSC/encoders/clocks.
