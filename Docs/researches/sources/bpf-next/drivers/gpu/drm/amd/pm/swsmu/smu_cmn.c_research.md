# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu_cmn.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu_cmn.c`
Purpose: common SMU messaging/feature/table utilities shared across AMDGPU SMU backends.

Important symbols/configuration:
- `smu_msg_v1_ops` implements the V1 mailbox protocol: send, wait, decode, debug-send.
- `smu_msg_v1_send_msg()` is the core state machine: mapping lookup, VF filtering, RAS gating, pre-poll, send, post-poll, error handling, optional out-arg readback.
- `smu_msg_v1_decode_response()` maps firmware response codes to Linux `-errno`.
- `smu_cmn_to_asic_specific_index()` translates common enums to ASIC-specific message/clock/feature/table/workload IDs.
- Feature helpers: `smu_cmn_feature_is_supported`, `smu_cmn_feature_is_enabled`, `smu_cmn_feature_update_enable_state`, `smu_cmn_set_pp_feature_mask`.
- Table helpers: `smu_cmn_update_table_read_arg`, `smu_cmn_get_metrics_table`, `smu_cmn_write_pptable`, `smu_cmn_write_watermarks_table`.

Dependencies:
- Uses `amdgpu.h`, `amdgpu_smu.h`, `soc15_common.h`, MMIO accessors `RREG32/WREG32`, RAS helpers, SR-IOV checks, and sysfs formatting helpers.
- Depends on `struct smu_context`, `smu_msg_ctl`, mapping arrays, and per-ASIC `ppt_funcs`.

Integration role:
- Central glue between generic power-management code and per-ASIC SMU implementations.
- Also provides user-visible formatting for DPM/PCIe/sysfs reporting and firmware version caching.

Risks:
- Message sequencing is sensitive to firmware hang state and mailbox reuse; incorrect locking or async usage can corrupt command flow.
- `smu_cmn_set_pp_feature_mask()` casts `feature_mask.bits` to `uint64_t *`; that assumes layout/size compatibility.
- Metrics cache is only 1 ms; callers relying on stronger freshness/stability must handle that explicitly.

Study notes:
- RAS-priority filtering is prominent: non-priority messages are blocked during fatal error handling.
- VF behavior is intentionally permissive: unsupported mailbox messages are dropped with success in some paths.
