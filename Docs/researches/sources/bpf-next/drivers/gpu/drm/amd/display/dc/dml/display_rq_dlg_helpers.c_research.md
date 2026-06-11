# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_rq_dlg_helpers.c

Source group: `group-001411-d8c6990abe42`
Grouped report: `Docs/researches/groups/group-001411-d8c6990abe42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_rq_dlg_helpers.c`
- Purpose: debug-only pretty printers for requestor-queue, deadline-generator, and TTU parameter/register structs.
- Important symbols: `print__rq_params_st()`, `print__rq_regs_st()`, `print__dlg_regs_st()`, and `print__ttu_regs_st()` are the top-level dump helpers; the `print__data_*` routines handle luma/chroma sub-structs.
- Dependencies: includes `display_rq_dlg_helpers.h` for struct declarations and `dml_logger.h` for `dml_print()`.
- Integration role: used by the RQ/DLG calculators to emit a readable trace of derived values and register encodings.
- Risks: there is no null checking or log throttling. In verbose builds these functions can dump large amounts of state.
- Study notes: these functions are useful for reverse-mapping register fields to conceptual inputs because they preserve the naming used by the calculation code.
