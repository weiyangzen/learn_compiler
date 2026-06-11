# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml_display_rq_dlg_calc.h

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml_display_rq_dlg_calc.h`
- Purpose: declares the RQ/DLG/TTU extraction API.
- Important symbols: prototypes for `dml_rq_dlg_get_rq_reg`, `dml_rq_dlg_get_dlg_reg`, and `dml_rq_dlg_get_arb_params`.
- Dependencies: includes DML core struct/define headers and forward-declares `display_mode_lib_st`.
- Integration role: used by utility/wrapper code to turn DML-programmed state into register structures without exposing calculation internals.
- Risks: callers must honor the documented precondition that mode programming has already run.
- Study notes: comments explicitly describe the intended testability and staging of the calculation functions.
