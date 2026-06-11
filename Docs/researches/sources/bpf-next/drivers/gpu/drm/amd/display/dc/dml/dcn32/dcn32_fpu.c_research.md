# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/dcn32_fpu.c

Source group: `group-001407-b91d23e1f0a4`
Grouped report: `Docs/researches/groups/group-001407-b91d23e1f0a4_research.md`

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
