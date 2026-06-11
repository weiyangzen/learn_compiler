# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_hwseq.c

Source group: `group-001427-4d7bc205f01c`
Grouped report: `Docs/researches/groups/group-001427-4d7bc205f01c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_hwseq.c`
- Purpose: Visible subset shows DCN2 hardware sequencing, especially where it extends or diverges from DCN1: richer color pipeline, ODM/GSL/phantom-pipe handling, writeback, DWB/MCIF, DSC power gating, DMData, SubVP/MALL-aware update sequencing, and more granular pipe-diff programming.
- Important symbols/configuration:
  - Color path: `dcn20_log_color_state`, `dcn20_set_input_transfer_func`, `dcn20_set_output_transfer_func`, `dcn20_set_blend_lut`, `dcn20_set_shaper_3dlut`, `dcn20_program_output_csc`.
  - Front-end orchestration: `dcn20_detect_pipe_changes`, `dcn20_program_front_end_for_ctx`, `dcn20_post_unlock_program_front_end`, `dcn20_update_dchubp_dpp`, `dcn20_program_pipe`.
  - Sync/locking: `dcn20_setup_gsl_group_as_lock`, `dcn20_pipe_control_lock`, `dcn20_enable_stream_timing`, `dcn20_update_odm`.
  - Power/init: `dcn20_enable_power_gating_plane`, `dcn20_dpp_pg_control`, `dcn20_hubp_pg_control`, `dcn20_dsc_pg_control`, `dcn20_fpga_init_hw`, `dcn20_enable_plane`, `dcn20_plane_atomic_disable`.
  - Bandwidth/writeback/vm: `dcn20_prepare_bandwidth`, `dcn20_optimize_bandwidth`, `dcn20_update_bandwidth`, `dcn20_enable_writeback`, `dcn20_disable_writeback`, `dcn20_init_vm_ctx`, `dcn20_init_sys_ctx`.
- Dependencies:
  - Pulls in more blocks than DCN1: `dcn20_resource`, `dcn20_dsc`, `mcif_wb`, `dchubbub`, `vm_helper`, HPO/128b132b link handling, DMUB P-state delegation, and writeback resources.
  - Uses many resource helpers (`resource_get_opp_heads_for_otg_master`, ODM helpers, SubVP helpers) and assumes richer `update_flags` modeling on both stream and plane states.
- Integration role: This file is the more incremental/diff-based programming model. Rather than always reprogramming a whole pipe, it detects specific changes and updates only affected sub-blocks, which is important for ODM, phantom pipes, immediate flips, bandwidth transitions, and DSC/HPO-era features.
- Risks:
  - State-space complexity is much higher than DCN1: phantom vs non-phantom, ODM topology changes, GSL assignment, MALL/SubVP, 128b/132b DP, and writeback all alter sequencing.
  - `update_flags` correctness is critical; a missed bit means stale hardware programming, while an extra bit may trigger unsafe reconfiguration.
  - Several paths explicitly rely on polling with tight microsecond loops and hardware pending bits; timing regressions could be platform-specific and hard to reproduce.
- Study notes:
  - Use this file comparatively: many functions are direct evolutions of DCN1 equivalents (`update_plane_addr`, `update_mpcc`, `enable_stream_timing`, `prepare/optimize_bandwidth`).
  - The best learning path is to follow `dcn20_program_front_end_for_ctx` and `dcn20_detect_pipe_changes`; together they explain the generation’s programming model.
  - The visible subset strongly suggests DCN2 moved more color processing to MPC/OGAM and added explicit support for partial updates, phantom pipes, and HPO/DP2-era link behavior.
