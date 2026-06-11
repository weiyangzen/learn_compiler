# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dpp.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dpp.h`
- Major per-pipe processing abstraction for the DCN Display Pipe and Plane block: scaling, color management, LUTs, CSC, cursor compositing, and histogram support.
- Important symbols are `struct dpp`, static `dpp_input_csc_matrix[]`, color/keyer helper structs, state/reg dump structs, and the large `dpp_funcs` vtable spanning degamma/regamma/shaper/3DLUT/blend LUT programming, scaler setup, cursor handling, CSC, histogram, deferred updates, and reset/clock control.
- Integration/risk notes: each `pipe_ctx.plane_res.dpp` uses this API; the struct caches runtime cursor and LUT state. Risks are broad feature surface, many color-space/matrix modes, and deferred-write behavior (`union defer_reg_writes`) that can hide ordering bugs.
