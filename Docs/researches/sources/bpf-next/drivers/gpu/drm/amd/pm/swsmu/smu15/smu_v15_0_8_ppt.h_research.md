# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_8_ppt.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_8_ppt.h`
Purpose: ASIC-specific SMU 15.0.8 header defining PPT/metrics layout and size limits for a new AMD GPU family.

Important symbols/configuration:
- Size constants such as `SMU_15_0_8_MAX_XCC`, `SMU_15_0_8_MAX_HBM_STACKS`, `SMU_15_0_8_MAX_JPEG` drive array dimensions and ABI expectations.
- `PPTable_t` is a compact power/clock/thermal capability table with per-domain limits and `init` state.
- `smu_v15_0_8_set_ppt_funcs(struct smu_context *smu)` is the entry point wiring this ASIC into the SMU backend.
- Under `SWSMU_CODE_LAYER_L2`, large field-list macros define three packed metrics classes via `DECLARE_SMU_METRICS_CLASS`: GPU metrics, GPU-board temperature metrics, and baseboard temperature metrics.

Dependencies:
- Pulls in `smu_cmn.h` for metrics encoding macros and class generation.
- Relies on common SMU/AMDGPU metric attribute/type/unit IDs from the common layer.

Integration role:
- This is mostly schema/ABI definition: other code can instantiate these metric classes and expose firmware metrics with explicit revisioned headers.
- The macro-based field lists avoid hand-writing packed structs and init functions.

Risks:
- Array bound mistakes are ABI bugs here; constants must match firmware exactly.
- Conditional compilation means some consumers may not see the metrics classes unless the right SMU layer macro is set.

Study notes:
- The metrics macros encode both metadata (`*_ftype`) and value storage per field.
- New sensor classes appear board/system oriented, beyond the usual GPU-only telemetry.
