# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml1_display_rq_dlg_calc.h

Source group: `group-001411-d8c6990abe42`
Grouped report: `Docs/researches/groups/group-001411-d8c6990abe42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml1_display_rq_dlg_calc.h`
- Purpose: public API for the DCN1 request-queue/deadline/TTU calculator.
- Important symbols: `dml1_extract_rq_regs()`, `dml1_rq_dlg_get_rq_params()`, and `dml1_rq_dlg_get_dlg_params()`.
- Dependencies: forward-declares `struct display_mode_lib` and includes `display_rq_dlg_helpers.h` so all relevant parameter/register structs are in scope.
- Integration role: entry point for callers that need either abstract RQ params or final register programming values.
- Risks: minimal header-level risk; callers must supply internally consistent pipe/system structs or the implementation will assert.
- Study notes: the comments are useful because they distinguish register-agnostic RQ parameter derivation from the later register-encoding step.
