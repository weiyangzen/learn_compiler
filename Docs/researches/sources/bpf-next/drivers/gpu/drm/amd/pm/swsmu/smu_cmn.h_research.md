# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu_cmn.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu_cmn.h`
Purpose: public common SMU header exposing messaging, table, feature, DPM, and metrics-construction utilities.

Important symbols/configuration:
- Declares `smu_msg_v1_ops`, `smu_msg_wait_response()`, `smu_msg_send_async_locked()`.
- Init macros like `smu_cmn_init_soft_gpu_metrics`, `smu_cmn_init_baseboard_temp_metrics`, etc. fill metric headers with `0xFF` defaults and revision fields.
- `DECLARE_SMU_METRICS_CLASS` generates packed metric structs plus inline init routines.
- `pcie_gen_to_speed()` uses exported `link_speed[]`.
- The `smu_cmn_update_table(...)` macro wraps `smu_cmn_update_table_read_arg(..., NULL, ...)`.

Dependencies:
- Includes `amdgpu_smu.h`; many declarations depend on SMU enums, table IDs, and metric header types from broader AMDGPU code.

Integration role:
- Shared contract between common SMU implementation and ASIC-specific headers like `smu_v15_0_8_ppt.h`.
- Provides the macro language that turns metric field lists into ABI-stable packed structures.

Risks:
- The metrics macros embed metadata fields adjacent to values, so any consumer assuming plain-value-only layout would be wrong.
- Layered `#if defined(SWSMU_CODE_LAYER_*)` guards affect symbol visibility and compile layering.

Study notes:
- The metrics scheme is self-describing: every field gets an encoded attribute descriptor plus storage.
- This header is both API surface and code generator.
