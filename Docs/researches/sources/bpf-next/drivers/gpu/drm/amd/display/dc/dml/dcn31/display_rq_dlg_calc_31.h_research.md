# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_rq_dlg_calc_31.h

Source group: `group-001406-111b5400b7ed`
Grouped report: `Docs/researches/groups/group-001406-111b5400b7ed_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_rq_dlg_calc_31.h`
- Purpose: public header for the DCN3.1 RQ/DLG calculator, exposing the two top-level functions that materialize register structs.
- Important symbols: `dml31_rq_dlg_get_rq_reg()` fills `display_rq_regs_st` from one `display_pipe_params_st`; `dml31_rq_dlg_get_dlg_reg()` fills `display_dlg_regs_st` and `display_ttu_regs_st` from an end-to-end pipe array plus pipe-selection and policy flags.
- Dependencies: includes `../display_rq_dlg_helpers.h`, which must provide the register structs and pipe parameter structs used in the prototypes. Forward-declares `struct display_mode_lib`.
- Integration role: defines the narrow external contract for consumers that want register-ready outputs without knowing the internal helper graph in the `.c` file.
- Risks: interface passes many booleans (`cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, `immediate_flip_support`) that are easy to misuse; some of these are currently ignored in the implementation, so the interface surface is broader than current behavior.
- Study notes: the comments are useful for intent, but there is a typo-level quality signal (“fucntions”), and the header does not document units/encodings; those must be learned from the implementation.
