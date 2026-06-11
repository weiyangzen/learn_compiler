# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuerror.h

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuerror.h`
- Error and warning code catalog for Wave5 firmware/system/codec reporting.
- Key symbols: common system errors like `WAVE5_SYSERR_QUEUEING_FAIL`, `WAVE5_SYSERR_VPU_STILL_RUNNING`, decoder syntax/spec errors for HEVC/AVC, and encoder warning `WAVE5_ETCWARN_FORCED_SPLIT_BY_CU8X8`.
- Dependencies: consumed by API/front-end code for retry/timeout/error classification.
- Integration role: makes opaque firmware status values actionable in driver control flow, especially close/flush/retry handling.
- Visible risks: encoder-side catalog is sparse compared with decoder-side definitions, so user-visible diagnostics may stay generic even when firmware exposes richer causes elsewhere.
- Study notes: `WAVE5_SYSERR_QUEUEING_FAIL` and `WAVE5_SYSERR_VPU_STILL_RUNNING` are the most operationally important in the shown encoder path.
