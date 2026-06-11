# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/dce_calcs.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/dce_calcs.h`
- Legacy DCE bandwidth/watermark calculation interface and data model, using `bw_fixed`.
- Important symbols are `enum bw_calcs_version`, the large constants enum `bw_defines`, immutable inputs `struct bw_calcs_dceip` and `struct bw_calcs_vbios`, the huge scratch/result carrier `struct bw_calcs_data`, and entry points `bw_calcs_init()` / `bw_calcs()`.
- Integration/risk notes: ties into `pipe_ctx`, `dc_state`, and `dce_bw_output`; comments point to spreadsheet-originated formulas. Risks are the enormous mutable calculation state, opaque enum-driven modes, and maintenance burden from spreadsheet-to-code translation where units and invariants are easy to break.
