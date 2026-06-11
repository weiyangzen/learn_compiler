# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/inc/dml2_internal_shared_types.h

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/inc/dml2_internal_shared_types.h`
- Purpose: central internal ABI header defining shared structs, scratch state, stage metadata, and function-pointer contracts for MCG, DPMM, core, PMO, and top orchestration.
- Important symbols: `display_configuation_with_meta`, stage1-5 state structs, `dml2_pstate_meta`, `dml2_pmo_instance`, `dml2_instance`, all `*_in_out` parameter structs, PMO strategy masks, and top optimization-local scratch types.
- Dependencies: external lib deps, top-level public types, and core shared types.
- Integration role: everything in this subset exchanges data through this header; it is the real contract surface between factories, PMO backends, core, and top orchestration.
- Risks: extremely high coupling, fixed-size arrays everywhere, union-based scratch reuse, and a persistent type-name typo (`display_configuation_with_meta`) that becomes part of the ABI. Any layout change has wide blast radius.
- Study notes: if tracing data flow, start here: `dml2_instance` owns component instances, shared clock tables, PMO options, and per-call scratch.
