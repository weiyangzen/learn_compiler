# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.c

Source group: `group-001437-859b10dbc8bf`
Grouped report: `Docs/researches/groups/group-001437-859b10dbc8bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.c`
- Purpose: DCN3.0 MPC implementation. It wires the function table and implements init, DWB muxing, output rate-control disable, OGAM programming, denorm/clamp, RMU shaper/3DLUT programming, gamut remap, output CSC, RMU allocation, register-state reads, and construction.
- Important symbols/configuration:
  - `mpc3_mpc_init`/`mpc3_mpc_init_single_inst` build on DCN1 init and forcibly disable MPC out rate/flow control.
  - OGAM path: `mpc3_get_ogam_current`, `mpc3_power_on_ogam_lut`, `mpc3_configure_ogam_lut`, `mpc3_program_luta/lutb`, `mpc3_set_output_gamma`.
  - Shaper/3DLUT path uses RMU blocks: `mpc3_program_shaper`, `mpc3_program_3dlut`, `mpc3_power_on_shaper_3dlut`, RAM select/mask helpers, and 10-bit vs 12-bit writers.
  - Gamut remap: `program_gamut_remap`, `mpc3_set_gamut_remap`, `read_gamut_remap`, `mpc3_get_gamut_remap`.
  - `dcn30_mpc_funcs` shows inheritance: many plane-management ops remain `mpc1_*`, blending stays `mpc2_update_blending`, while DCN3 overrides color/RMU features.
- Dependencies:
  - `reg_helper.h` for `REG_SET/GET/UPDATE/WAIT`.
  - `dcn30_cm_common.h` and `dcn10_cm_common.h` for LUT/matrix programming helpers.
  - `basics/conversion.h` for matrix conversion.
  - `dc.h` for debug flags and core context.
- Integration role: this is the first visible generation where MPC owns more of the color pipeline: OGAM, shaper, 3DLUT, gamut remap, and RMU muxing around each MPCC/OPP path.
- Risks:
  - Many mode values are magic numbers (`0`, `1`, `2`, `0xf`, mask bits `0x1/0x2/0x4/0x8`).
  - No local bounds checking for `mpcc_id`, `opp_id`, `rmu_idx`, or `dwb_id`.
  - Power sequencing is debug-flag dependent; some paths always power off, some only if low-power is enabled.
  - Failure handling is mostly `BREAK_TO_DEBUGGER`, not recovery.
- Study notes:
  - The code uses ping-pong RAM switching almost everywhere to update LUTs without tearing.
  - DCN3 adds per-RMU shaper/3DLUT blocks, while OGAM still hangs off each MPCC.
  - `mpc3_read_mpcc_state` is a good summary of what hardware state this generation considers important.
