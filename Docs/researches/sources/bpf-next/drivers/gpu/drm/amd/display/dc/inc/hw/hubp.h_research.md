# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/hubp.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/hubp.h`
- Public abstraction for HUBP, the per-pipe fetch/format/viewport/cursor front-end of DCN.
- Important symbols are cursor and 3DLUT-related enums, `struct hubp`, `struct surface_flip_registers`, and the large `hubp_funcs` vtable for DLG/TTU/RQ setup, VM/PTE programming, surface config/flip, blanking, cursor, disconnect/reset/init, DMData, triple-buffer/GSL control, pstate/MALL/subVP handling, mcache programming, 3DLUT fast-load, and diagnostics like read-line/DET-error queries.
- Integration/risk notes: each `pipe_ctx.plane_res.hubp` is central to plane enable/update sequencing and interacts heavily with `hubbub`, `dpp`, `timing_generator`, DML2 register sets, and HWSS block sequences. Risks are sequencing sensitivity around flips/blanking/pstate locks, complex cursor state, and per-format/tiling/VM coupling hidden behind this large interface.
