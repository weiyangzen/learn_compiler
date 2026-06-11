# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_6_ppt.h

Source group: `group-001605-a76134dc504a`
Grouped report: `Docs/researches/groups/group-001605-a76134dc504a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_6_ppt.h`
- Purpose: shared definitions for the SMU 13.0.6 family backend, including capability flags, lightweight cached PPTable layout, extern hooks, and generated metrics schema declarations.
- Important symbols/configuration: UMD pstate index constants (`SMU_13_0_6_UMD_PSTATE_*`); `PPTable_t` cache fields for power/clock/serial metadata; `enum smu_v13_0_6_caps` capability bits consumed throughout the `.c` file; fixed array bounds for XGMI/GFX/XCC/VCN/JPEG/AID/HBM metrics.
- External API: exports `smu_v13_0_6_set_ppt_funcs()`, capability/metrics helpers, and a set of 13.0.12 compatibility hooks used by the 13.0.6 implementation when MP1 IP version is 13.0.12.
- Metrics ABI role: under `SWSMU_CODE_LAYER_L2`, the `SMU_13_0_6_METRICS_FIELDS` and `SMU_13_0_6_PARTITION_METRICS_FIELDS` macro lists define the shape of generated `smu_v13_0_6_gpu_metrics` and `smu_v13_0_6_partition_metrics` classes via `DECLARE_SMU_METRICS_CLASS`. This is the local schema contract for exported GPU/XCP metrics.
- Dependencies: pulls in `smu_cmn.h` only for the L2 section; otherwise depends on types and enums declared in other SMU/AMDGPU headers.
- Risks: `PPTable_t` and the generated metrics classes are ABI-sensitive layouts, so field order/array sizes matter; `SMU_CAP(x)` macro is a token concatenation helper, not a mask by itself, so misuse would be easy outside this pattern-heavy code.
- Study notes: read this header before the `.c` file if you need the vocabulary for capability checks and metrics structures; the macro field lists are the quickest way to see what telemetry the backend intends to expose.
