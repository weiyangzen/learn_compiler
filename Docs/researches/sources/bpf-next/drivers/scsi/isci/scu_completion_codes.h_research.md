# Research: sources/bpf-next/drivers/scsi/isci/scu_completion_codes.h

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/scu_completion_codes.h`
- Purpose: defines SCU completion-code bitfields, extraction/normalization macros, and normalized transport-layer completion constants.
- Important symbols/configuration: `SCU_GET_COMPLETION_TYPE/STATUS/TL_STATUS/INDEX/FRAME_INDEX`, `SCU_MAKE_COMPLETION_STATUS()`, and `SCU_NORMALIZE_COMPLETION_STATUS()` are the main decode helpers used by request logic.
- Integration role: `request.c` uses these macros pervasively to classify good completions, early responses, transport errors, open rejects, and unsolicited-frame indices.
- Risks: this file behaves like hardware ABI. Macro correctness and exact shifts/masks are critical. Two constants use `((U32)...)` instead of `((u32)...)`, which is suspicious and may depend on an external typedef/macro not visible here. Several symbolic names intentionally alias the same numeric code, so readers must interpret them by protocol context.
- Study notes: normalized constants are pre-shift values; comparisons against raw completion words usually go through `SCU_MAKE_COMPLETION_STATUS(...)` or `SCU_GET_COMPLETION_TL_STATUS(...)`.
