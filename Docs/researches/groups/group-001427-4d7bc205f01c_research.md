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

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_hwseq.h`
- Purpose: Public declaration surface for the DCN1 hardware-sequencer implementation.
- Important symbols/configuration:
  - Exposes constructor `dcn10_hw_sequencer_construct`.
  - Declares the major entry points implemented in `dcn10_hwseq.c`: stream timing, pipe programming, bandwidth prep/optimize, cursor/csc/gamma, power gating, stereo, clock control, hw logging, and underflow/status helpers.
  - Also advertises interop with older DCE routines (`dce110_apply_ctx_to_hw`, `dce110_power_down`, `dce110_*` audio/backlight/link helpers), which signals that DCN1 reuses large parts of DCE sequencing.
- Dependencies:
  - Includes `core_types.h` and `hw_sequencer_private.h`; almost every prototype operates on `struct dc`, `struct pipe_ctx`, `struct dc_state`, or hardware block abstractions declared elsewhere.
- Integration role: Serves as the boundary between DCN1 sequencing code and the constructor/binding layer in `dcn10_init.c`, plus any other display-core modules that need direct prototypes.
- Risks:
  - The header mixes pure DCN1 APIs with inherited DCE routines, so ownership is not obvious from names alone.
  - A few declared functions are not visible in the provided subset (`dcn10_get_hw_state`, `dcn10_clear_status_bits`, `dcn10_disconnect_pipes`), so readers should not assume full local coverage from this manifest.
- Study notes:
  - Use this file as an index of the DCN1 sequencing surface.
  - Group the prototypes by responsibility: init/reset, per-pipe programming, synchronization/locking, color/cursor, and bandwidth/power.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_init.c`
- Purpose: Binds function tables for DCN1 by populating `struct hw_sequencer_funcs` and `struct hwseq_private_funcs`.
- Important symbols/configuration:
  - `dcn10_funcs`: public `dc->hwss` operations used by higher display-core layers. Mixes DCN1-specific entries (`dcn10_program_gamut_remap`, `dcn10_prepare_bandwidth`, `dcn10_pipe_control_lock`) with reused DCE/DCN2 routines (`dce110_apply_ctx_to_hw`, `dcn20_program_front_end_for_ctx`).
  - `dcn10_private_funcs`: lower-level `dc->hwseq->funcs` callbacks for internal sequencing, including pipe init/programming, power gating, VGA disable, BIOS init, and input/output transfer functions.
  - `dcn10_hw_sequencer_construct`: single constructor that installs both tables.
- Dependencies:
  - Depends on `hw_sequencer_private.h`, `dce110/dce110_hwseq.h`, `dcn10/dcn10_hwseq.h`, and `dcn20/dcn20_hwseq.h`.
  - The explicit reference to `dcn20_program_front_end_for_ctx` is notable: DCN1 adopts a newer front-end programming routine from DCN2 in this tree.
- Integration role: Central dispatch configuration point; without this file, `dc->hwss`/`dc->hwseq->funcs` would not resolve to concrete generation-specific behavior.
- Risks:
  - Cross-generation table composition can hide behavior changes. For example, a DCN1 build path may actually execute DCE110 or DCN20 code for specific phases.
  - `NULL` entries (`apply_ctx_for_surface`, `disable_stream_gating`, `enable_stream_gating`, `dsc_pg_control`, `init_blank`) define capability gaps that callers must tolerate.
- Study notes:
  - This file is the fastest way to answer “which implementation actually runs for operation X on DCN1?”
  - Compare table entries against the large implementation file to understand which logic is native DCN1 versus inherited.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_init.h`
- Purpose: Minimal constructor header for DCN1 sequencer initialization.
- Important symbols/configuration:
  - Declares only `dcn10_hw_sequencer_construct(struct dc *dc)`.
- Dependencies:
  - Forward-declares `struct dc`; intentionally keeps compile-time coupling small.
- Integration role: Lightweight include for modules that need to instantiate DCN1 sequencing without importing the full prototype surface in `dcn10_hwseq.h`.
- Risks:
  - Very thin header; callers needing per-function access must include the richer header instead.
- Study notes:
  - Treat this as the generation entry-point header, not the operational API header.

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

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_hwseq.h`
- Purpose: Declaration surface for DCN2 sequencing helpers visible in the provided implementation subset.
- Important symbols/configuration:
  - Declares DCN2-specific functionality for change detection, front-end programming, ODM updates, GSL locking, blend/shaper/3DLUT programming, DSC power gating, writeback, VM init, DMData, FPGA init, and blank-pattern generation.
  - Compared with the DCN1 header, this interface is broader and exposes newer-generation concerns directly.
- Dependencies:
  - Includes `hw_sequencer_private.h`; all prototypes depend on shared display-core state and hardware block structures defined elsewhere.
- Integration role: Acts as the module API for DCN2 sequencing and as the prototype source for any generation-specific constructor/binding layer not shown in this prompt.
- Risks:
  - Like the DCN1 header, it lists more capability than any one caller likely needs; understanding call ownership requires pairing it with the function-table constructor in the relevant init file.
  - Some semantics are subtle from names alone, especially `detect_pipe_changes`, `setup_gsl_group_as_lock`, and `post_unlock_reset_opp`.
- Study notes:
  - Read this header as a feature map for what DCN2 adds over DCN1: ODM, GSL, writeback, DSC/VM plumbing, richer color pipeline, and diff-based update machinery.
