# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_rq_dlg_calc_21.h

Source group: `group-001403-29480b45140d`
Grouped report: `Docs/researches/groups/group-001403-29480b45140d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_rq_dlg_calc_21.h`

Purpose: public interface for the DCN2.1 request-queue and DLG/TTU calculator.

Important symbols/configuration:
- Declares opaque `struct display_mode_lib`.
- Exposes `dml21_rq_dlg_get_rq_reg()` for RQ register derivation from `display_pipe_params_st`.
- Exposes `dml21_rq_dlg_get_dlg_reg()` for DLG/TTU register derivation from end-to-end pipe arrays plus state toggles: `cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, `immediate_flip_support`.

Dependencies:
- Includes `dm_services.h` and `../display_rq_dlg_helpers.h`, so the interface is tightly coupled to AMD display helper types and service macros.
- The function signatures depend on `display_rq_regs_st`, `display_dlg_regs_st`, `display_ttu_regs_st`, `display_pipe_params_st`, and `display_e2e_pipe_params_st` definitions from included headers.

Integration role:
- Serves as the boundary consumed by test or driver code wanting hardware register values out of DML without touching the internal helper graph in the `.c` file.

Risks:
- Header comments describe “main entry point for test,” which suggests a narrow contract; callers must already populate fairly rich pipe/e2e structures correctly.
- Toggle arguments on `dml21_rq_dlg_get_dlg_reg()` are passed through even though the implementation ignores some of them, which can mislead callers about actual effect.

Study notes:
- This header is small but important for identifying the two supported calculation modes: RQ-only and full DLG/TTU.
