# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/dcn32_fpu.h

Source group: `group-001407-b91d23e1f0a4`
Grouped report: `Docs/researches/groups/group-001407-b91d23e1f0a4_research.md`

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
