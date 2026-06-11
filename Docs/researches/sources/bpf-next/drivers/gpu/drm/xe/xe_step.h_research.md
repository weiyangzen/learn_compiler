# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_step.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_step.h`
- Purpose: Public stepping conversion/query interface.
- Important symbols/config: Declares platform/pre-GMDID/GMDID setters, `xe_step_to_gmdid()`, and `xe_step_name()`.
- Dependencies/integration/risk/study: Thin wrapper over `xe_step.c` and `xe_step_types.h`. Useful when tracing how firmware/IP revision fields become workaround selectors.
