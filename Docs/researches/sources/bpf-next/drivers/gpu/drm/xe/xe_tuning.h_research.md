# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tuning.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tuning.h`
- Purpose: public API for tuning initialization, processing, and dump support.
- Important symbols: `xe_tuning_init`, `xe_tuning_process_gt`, `xe_tuning_process_engine`, `xe_tuning_process_lrc`, `xe_tuning_dump`.
- Dependencies/integration: included by GT/engine setup code and debug/reporting paths.
- Risks/study notes: header is deliberately thin; all policy lives in the `.c` tables.
