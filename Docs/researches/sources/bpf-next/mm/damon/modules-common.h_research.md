# Research: sources/bpf-next/mm/damon/modules-common.h

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/damon/modules-common.h`
- Purpose: shared module-parameter macro definitions and helper declaration for DAMON policy modules.
- Important symbols: parameter bundle macros for monitoring attrs, quota values, watermarks, and stats; declaration of `damon_modules_new_paddr_ctx_target()`.
- Dependencies: `module_param*` infrastructure and the exact field names of DAMON structs passed into the macros.
- Integration role: standardizes module parameter exposure patterns across DAMON modules.
- Risks: macro use directly exports internal struct fields as module params, so field naming/layout changes would ripple into module code.
