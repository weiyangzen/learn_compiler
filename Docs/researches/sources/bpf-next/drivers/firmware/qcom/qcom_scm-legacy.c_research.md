# Research: sources/bpf-next/drivers/firmware/qcom/qcom_scm-legacy.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/qcom/qcom_scm-legacy.c`
- Purpose: legacy Qualcomm SCM transport using older command/response shared-memory layout plus SMC invocation.
- Important symbols: `struct scm_legacy_command`, `struct scm_legacy_response`, `scm_legacy_call()`, `scm_legacy_call_atomic()`, helper `__scm_legacy_do()`.
- Dependencies/integration: used by `qcom_scm.c` when convention probing selects `SMC_CONVENTION_LEGACY`; relies on DMA-mapped coherent buffers and `qcom_scm_remap_error()`.
- Behavior: non-atomic path allocates a contiguous command+response block, fills 32-bit little-endian args, maps it for DMA, invokes secure world, then polls `rsp->is_complete` and copies up to `MAX_QCOM_SCM_RETS`.
- Risks: legacy ABI is 32-bit oriented (`__le32` arguments/results), assumes polling on `is_complete`, and uses a global mutex for serialization. Atomic mode hard-limits to 5 args / 3 return values.
- Study notes: compare this file with `qcom_scm-smc.c`; the contrast shows the migration from mailbox-style shared buffers to SMCCC-style register/ext-arg calling.
