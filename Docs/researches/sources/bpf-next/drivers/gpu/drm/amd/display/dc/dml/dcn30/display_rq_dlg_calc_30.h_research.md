# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_rq_dlg_calc_30.h

Source group: `group-001405-52b077ae470b`
Grouped report: `Docs/researches/groups/group-001405-52b077ae470b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_rq_dlg_calc_30.h`
- Purpose: public interface for the DCN3.0 RQ/DLG calculator implementation.
- Important symbols: `dml30_rq_dlg_get_rq_reg()` returns request-queue register fields from one `display_pipe_params_st`; `dml30_rq_dlg_get_dlg_reg()` returns DLG/TTU register fields for one pipe within an end-to-end pipe array and exposes policy toggles such as `cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, and `immediate_flip_support`.
- Dependencies: includes `display_rq_dlg_helpers.h` for the register/parameter struct types and forward-declares `struct display_mode_lib`.
- Integration role: this header is the stable call surface used by higher-level DCN code after DML has populated clocks, timing, and bandwidth state.
- Risks: API is thin and makes correctness depend on caller-provided struct initialization and coherent `mode_lib` contents; there is no validation contract described here beyond comments.
- Study notes: comments clarify that the functions are intended to populate already-defined register structs, not to own DML state setup.
