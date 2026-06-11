# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20.h

Source group: `group-001401-33d42664d4af`
Grouped report: `Docs/researches/groups/group-001401-33d42664d4af_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20.h`

Purpose: public DCN2.0 interface for converting display pipe descriptions into hardware-facing RQ, DLG, and TTU register structs. This header is declaration-only; it exposes the calculation entry points without showing implementation details.

Important symbols/configuration: `dml20_rq_dlg_get_rq_reg()` fills `display_rq_regs_st` from one `display_pipe_params_st`. `dml20_rq_dlg_get_dlg_reg()` fills `display_dlg_regs_st` and `display_ttu_regs_st` from an `display_e2e_pipe_params_st` array plus policy toggles `cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, and `immediate_flip_support`. The forward-declared `struct display_mode_lib` is the central context object.

Dependencies: includes `../display_rq_dlg_helpers.h`, so all register/pipe parameter types come from the shared helper layer rather than this header. The API shape implies tight coupling to AMD DML type definitions and register packing conventions.

Integration role: this is a narrow contract layer between higher-level mode validation / pipe setup code and the DCN2 register programming path. The boolean knobs suggest the caller can request alternate timing assumptions without changing pipe descriptions.

Risks and study notes: because only prototypes are present, correctness depends entirely on out-of-line implementation and helper struct definitions. The API is hardware-specific and register-encoding-sensitive, so any signature drift or helper struct layout change would propagate widely.
