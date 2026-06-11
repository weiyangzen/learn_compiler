# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_rq_dlg_calc_314.h

Source group: `group-001407-b91d23e1f0a4`
Grouped report: `Docs/researches/groups/group-001407-b91d23e1f0a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_rq_dlg_calc_314.h`
Purpose: public header for the DCN3.14 RQ/DLG calculator. It declares the two exported calculation entry points and documents their intended use.

Important symbols/configuration:
- `dml314_rq_dlg_get_rq_reg(...)`: fills `display_rq_regs_st` from a single `display_pipe_params_st`.
- `dml314_rq_dlg_get_dlg_reg(...)`: fills `display_dlg_regs_st` and `display_ttu_regs_st` from compacted end-to-end pipe data plus enable flags.
- Includes `../display_rq_dlg_helpers.h`, which appears to define the register/result structs used in the signatures.

Dependencies:
- Forward-declares `struct display_mode_lib`.
- Relies on helper struct types from `display_rq_dlg_helpers.h` and on DML pipe-param types from elsewhere.

Integration role:
- This is the stable interface used by callers that already have DML pipe descriptions and need hardware register payloads.
- The comments frame these functions as test-visible, implying they serve both production programming and validation/tooling flows.

Risks:
- Commented contracts are helpful but incomplete; there is no validation API or explicit error return.
- Boolean flags in `dml314_rq_dlg_get_dlg_reg` (`cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, `immediate_flip_support`) are semantically dense and easy to misuse.

Study notes:
- Match this header against the `.c` definitions to see which parameters are currently ignored; several booleans are explicitly cast to `(void)` in the implementation.
- The split between single-pipe RQ and multi-pipe DLG/TTU mirrors the implementation structure.
