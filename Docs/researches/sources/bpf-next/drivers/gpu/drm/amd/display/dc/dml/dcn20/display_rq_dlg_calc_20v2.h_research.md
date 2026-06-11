# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20v2.h

Source group: `group-001401-33d42664d4af`
Grouped report: `Docs/researches/groups/group-001401-33d42664d4af_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20v2.h`

Purpose: public declaration layer for the DCN2 v2 calculator implemented in the companion `.c` file. It exposes the register-generation API for callers that need either RQ-only output or full DLG/TTU output.

Important symbols/configuration: declares `dml20v2_rq_dlg_get_rq_reg()` and `dml20v2_rq_dlg_get_dlg_reg()` with the same parameter model as the non-v2 header, including the policy booleans for power-state, VM, viewport, and immediate-flip assumptions. The interface is centered on `display_mode_lib` plus helper-defined register and pipe structs.

Dependencies: includes `../display_rq_dlg_helpers.h`; the declared API is therefore dependent on that shared type layer. `struct display_mode_lib` is only forward-declared here.

Integration role: this header is the versioned entry point that lets other DML/DC code select the “20v2” implementation without knowing internal helper routines. It preserves a stable call contract while the `.c` file contains the hardware formulas.

Risks and study notes: the surface area is small, but the broad parameter list signals hidden complexity and version skew risk between `20` and `20v2`. Since the booleans are part of the exported API, verify actual implementation support before assuming each flag changes behavior.
