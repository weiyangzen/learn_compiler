## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.h`
Purpose: tiny public header for the DCN3.14 display mode / VBA layer. It exposes the entry points that higher-level code uses to recalculate mode support and writeback clock requirements.

Important symbols/configuration:
- `dml314_recalculate(struct display_mode_lib *mode_lib)`: likely top-level recomputation hook for the DCN3.14 model instance.
- `dml314_ModeSupportAndSystemConfigurationFull(...)`: full mode-support/system-config evaluation entry.
- `dml314_CalculateWriteBackDISPCLK(...)`: computes writeback DISPCLK from pixel format, clocks, scaling ratios, taps, widths, `HTotal`, and line buffer size.

Dependencies:
- Depends on `struct display_mode_lib` and `enum source_format_class` definitions from other DML headers.
- Pure declaration file; no local constants or inline logic.

Integration role:
- This is part of the ABI surface inside the AMD DML block for DCN3.14.
- The writeback function is especially important because it exposes a stable, parameter-heavy interface that other DC code can call without knowing implementation details.

Risks:
- No type-level units are encoded; callers must supply MHz, ratios, taps, and pixel counts correctly.
- Header alone gives no contract on valid ranges or error handling.

Study notes:
- Read this together with the corresponding `.c` implementation to understand how `display_mode_lib` state is mutated and how writeback clock budgeting is derived.
- The narrow API suggests most state lives in `mode_lib`, not in explicit function parameters.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_rq_dlg_calc_314.c`
Purpose: core DCN3.14 request-queue (`RQ`), display logic generator (`DLG`), and time-to-use (`TTU`) calculator. It converts source/surface/timing/scaler/DML-VBA inputs into register-ready structs for HUBP/DLG/TTU programming.

Important symbols/configuration:
- Front-door APIs:
  - `dml314_rq_dlg_get_rq_reg(...)`
  - `dml314_rq_dlg_get_dlg_reg(...)`
- Surface/request helpers:
  - `CalculateBytePerPixelAnd256BBlockSizes(...)`: maps source format and tiling to byte-per-pixel and 256B block geometry.
  - `is_dual_plane(...)`: identifies 4:2:0 / RGBE-alpha dual-plane layouts.
  - `handle_det_buf_split(...)`: decides DET buffer split and whether 128B requests are needed.
  - `get_meta_and_pte_attr(...)`: computes swath, meta, dpte, chunk, row, and group sizing.
  - `get_surf_rq_param(...)` / `dml_rq_dlg_get_rq_params(...)`: build per-pipe/per-plane RQ model state.
- Register extraction:
  - `extract_rq_sizing_regs(...)`
  - `extract_rq_regs(...)`
- DLG/TTU computation:
  - `get_refcyc_per_delivery(...)`: central refclk-cycle delivery timing helper.
  - `calculate_ttu_cursor(...)`: cursor-specific request cadence logic.
  - `dml_rq_dlg_get_dlg_params(...)`: large routine that mixes local geometry math with many VBA getter outputs and writes final `display_dlg_regs_st` / `display_ttu_regs_st`.

Dependencies:
- Includes `display_mode_lib.h`, `display_mode_vba.h`, `dml_inline_defs.h`, and its local header.
- Uses many DML math/logging/assert helpers: `dml_log2`, `dml_floor`, `dml_ceil`, `dml_pow`, `dml_round_to_multiple`, `dml_min`, `dml_print`, `ASSERT`.
- Pulls numerous timing/prefetch/watermark values from external VBA helper functions such as `get_vstartup`, `get_dst_y_prefetch`, `get_refcyc_per_line_delivery_*`, `get_wm_*`.

Integration role:
- This file is the bridge between abstract DML/VBA bandwidth results and concrete hardware register programming fields.
- It also reconciles pipe-local geometry with system-level decisions such as ODM combine, host VM, interlace, cursor support, immediate flip, and dynamic metadata.
- The outputs are meant to be consumed directly by register programming paths in the display driver.

Risks:
- Heavy use of implicit units and fixed-point encodings (`* 2^19`, `* 2^10`, `* 2^2`) makes misuse easy.
- Many branches depend on format/tiling/layout special cases; adding a new format or tiling mode is error-prone.
- Several comments show known uncertainty or technical debt: `FIXME`, “magic!”, “TODO”, warning prints, and assumptions like `src->num_cursors <= 1`.
- Integer truncation and mixed integer/float math are common; small boundary mistakes could change programmed register values.
- Debug prints are unconditional in some paths, while others are gated by `__DML_RQ_DLG_CALC_DEBUG__`, so logging behavior is uneven.

Study notes:
- A useful reading order is: format/block sizing -> DET split -> meta/PTE geometry -> RQ reg extraction -> DLG/TTU assembly.
- Watch how `rq_param` carries three layers of state: `sizing`, `dlg`, and `misc`.
- The code repeatedly compares its locally derived numbers with “From VBA” values; that is a strong clue this implementation mirrors spreadsheet/model behavior and should be read as hardware-formatted post-processing, not an independent bandwidth solver.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_rq_dlg_calc_314.h`
Purpose: public header for the DCN3.14 RQ/DLG calculator. It declares the two exported calculation entry points and documents their intended use.

Important symbols/configuration:
- `dml314_rq_dlg_get_rq_reg(...)`: fills `display_rq_regs_st` from a single `display_pipe_params_st`.
- `dml314_rq_dlg_get_dlg_reg(...)`: fills `display_dlg_regs_st` and `display_ttu_regs_st` from compacted end-to-end pipe data plus enable flags.
- Includes `../display_rq_dlg_helpers.h`, which appears to define the register/result structs used in the signatures.

Dependencies:
- Forward-declares `struct display_mode_lib`.
- Relies on helper struct types from `display_rq_dlg_helpers.h` and on DML pipe-param types from elsewhere.

Integration role:
- This is the stable interface used by callers that already have DML pipe descriptions and need hardware register payloads.
- The comments frame these functions as test-visible, implying they serve both production programming and validation/tooling flows.

Risks:
- Commented contracts are helpful but incomplete; there is no validation API or explicit error return.
- Boolean flags in `dml314_rq_dlg_get_dlg_reg` (`cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, `immediate_flip_support`) are semantically dense and easy to misuse.

Study notes:
- Match this header against the `.c` definitions to see which parameters are currently ignored; several booleans are explicitly cast to `(void)` in the implementation.
- The split between single-pipe RQ and multi-pipe DLG/TTU mirrors the implementation structure.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/dcn32_fpu.c`
Purpose: large DCN3.2 floating-point bandwidth, watermark, pipe-topology, SubVP/FPO, and bounding-box orchestration layer. It sits above DML core math and below display resource programming, coordinating validation, clock tables, phantom pipes, split/merge policy, and watermark/DLG population.

Important symbols/configuration:
- Static platform descriptors:
  - `dcn3_2_ip`: hardcoded IP capabilities such as DET size, chunk sizes, scaler limits, DSC limits, DPTE buffer sizes, cursor buffer sizes.
  - `dcn3_2_soc`: hardcoded/default SoC bounding box with clocks, latencies, bandwidth derates, channel widths, MALL size, and spread-spectrum factors.
  - `subvp_high_refresh_list`, `subvp_active_margin_list`: policy allowlists for SubVP usage.
- Watermark / validation / DLG entry points:
  - `dcn32_build_wm_range_table_fpu(...)`
  - `dcn32_internal_validate_bw(...)`
  - `dcn32_calculate_wm_and_dlg_fpu(...)`
  - `dcn32_update_bw_bounding_box_fpu(...)`
- SubVP / phantom / FPO logic:
  - `dcn32_find_dummy_latency_index_for_fw_based_mclk_switch(...)`
  - `dcn32_helper_populate_phantom_dlg_params(...)`
  - `dcn32_set_phantom_stream_timing(...)`
  - `dcn32_assign_subvp_pipe(...)`, `dcn32_enough_pipes_for_subvp(...)`
  - `subvp_subvp_schedulable`, `subvp_drr_schedulable`, `subvp_vblank_schedulable`
  - `dcn32_allow_subvp_with_active_margin(...)`, `dcn32_allow_subvp_high_refresh_rate(...)`
  - `dcn32_assign_fpo_vactive_candidate(...)`, `dcn32_find_vactive_pipe(...)`
- Pipe split/merge and ODM/MPC management:
  - `pipe_slice_table` and helpers
  - `update_pipes_with_split_flags(...)`
  - `dcn32_apply_merge_split_flags_helper(...)`
  - `dcn32_split_stream_for_mpc_or_odm(...)`
- Clock/bounding-box synthesis:
  - `build_synthetic_soc_states(...)`
  - `dcn32_patch_dpm_table(...)`
  - `dcn32_get_optimal_dcfclk_fclk_for_uclk(...)`
  - `dcn32_set_clock_limits(...)`
  - `dcn32_override_min_req_memclk(...)`

Dependencies:
- Includes multiple generation-specific resource headers (`dcn20`, `dcn30`, `dcn32`), DML VBA headers, SMU watermark interface definitions, `link_service.h`, and `dc_state_priv.h`.
- Uses many external driver helpers and DML getters: `populate_dml_pipes`, `dml_get_voltage_level`, `get_vstartup`, `get_wm_*`, `get_dispclk_calculated`, `resource_*`, `dc_state_*`, `dcn20_validate_apply_pipe_split_flags`, `dcn20_validate_dsc`, and more.
- Assumes floating-point is enabled via `dc_assert_fp_enabled()` across most entry points.

Integration role:
- This is the policy-heavy control layer for DCN3.2 bandwidth validation.
- It does not just compute numbers; it mutates context topology, adds/removes phantom pipes, adjusts DML operating assumptions, retries validation under different policies, and then populates clock, watermark, DLG, TTU, DET, and MALL state back into `dc_state`.
- It is the place where ASIC defaults, firmware clock tables, BIOS overrides, and driver debug knobs converge.

Risks:
- High complexity and strong side effects: validation can repopulate pipes, split/merge topology, alter DML latency assumptions, and retry at different voltage/pstate policies.
- Many policy decisions are encoded as ad hoc thresholds or allowlists: refresh bands, hardcoded margins, `+16` phantom-line margin, fallback clock constants, “dummy pstate” table sizes.
- Multiple modes interact: SubVP, DRR, VBLANK, VACTIVE, ODM power optimization, MPO, PSR, FPO, test patterns, DSC, HDMI restrictions. Regression surface is large.
- Several routines assume small fixed table sizes or specific DPM layouts; array indexing around clock tables and voltage states is sensitive.
- The same global/static SoC/IP structures are mutated at runtime from BIOS/debug data, which makes ordering and reinitialization correctness important.
- There are explicit workarounds and WA comments; behavior is intentionally not purely model-driven.

Study notes:
- Read this as three intertwined layers: static platform description (`dcn3_2_ip` / `dcn3_2_soc`), validation/topology policy, and final clock/watermark/DLG materialization.
- `dcn32_internal_validate_bw` is the main control-flow hub; most interesting interactions route through it.
- `dcn32_calculate_wm_and_dlg_fpu` is the post-validation consolidation step that turns the accepted mode into programmed clock/watermark state.
- The file contains both algorithmic helpers and driver policy. Separating “math/model” from “topology/policy” mentally makes it easier to follow.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/dcn32_fpu.h`
Purpose: exported interface for the DCN3.2 floating-point bandwidth/watermark/DLG layer.

Important symbols/configuration:
- Watermark / DLG / bbox APIs:
  - `dcn32_build_wm_range_table_fpu(...)`
  - `dcn32_calculate_wm_and_dlg_fpu(...)`
  - `dcn32_update_bw_bounding_box_fpu(...)`
- Validation / SubVP / FPO helpers:
  - `dcn32_internal_validate_bw(...)`
  - `dcn32_helper_populate_phantom_dlg_params(...)`
  - `dcn32_set_phantom_stream_timing(...)`
  - `dcn32_find_dummy_latency_index_for_fw_based_mclk_switch(...)`
  - `dcn32_assign_fpo_vactive_candidate(...)`
  - `dcn32_find_vactive_pipe(...)`
- Clock and pipe helpers:
  - `dcn32_patch_dpm_table(...)`
  - `dcn32_zero_pipe_dcc_fraction(...)`
  - `dcn32_override_min_req_memclk(...)`
  - `dcn32_set_clock_limits(...)`

Dependencies:
- Includes `clk_mgr_internal.h`, so this header is tied directly to display clock-management internals.
- Uses many DC/DML structs in signatures without declaring them locally; the including environment must already provide them.

Integration role:
- Collects the DCN3.2-specific public entry points consumed by clock manager, resource validation, and programming flows.
- Exposes both top-level operations and narrower helpers, implying callers in this subsystem are fairly tightly coupled.

Risks:
- Broad API surface exposes many internal policy hooks rather than a minimal abstraction boundary.
- Header-level coupling to internal types means any struct churn in DC/DML can ripple through many users.

Study notes:
- Compare this header with the `.c` file to identify which functions are true subsystem entry points versus helper exports retained for cross-file coordination.
- The presence of both validation and post-validation routines in one header reflects how tightly clock policy and bandwidth programming are linked in this codepath.
