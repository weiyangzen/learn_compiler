# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/mpc.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/mpc.h`
- Purpose: declares the Multiple Pipe/Plane Combiner interface, tree model, and post-blend color-management hooks.
- Important symbols: blend/alpha enums, `mpcc_blnd_cfg`, `mpcc`, `mpc_tree`, `mpc`, register-state structs, and a very large `mpc_funcs` table covering tree edits, CSC/gamma/LUT programming, DWB muxing, RMU acquisition, and fast-load RMCM flow.
- Dependencies/integration: consumes `hw_shared.h`, `transform.h`, `dc_types.h`; it is the center point where DPP outputs become OPP inputs and where 1D/3D LUTs are applied.
- Risks/study notes: tree integrity is crucial because MPCC nodes model hardware mux state; RMU/LUT APIs have paired acquire/release and bank-selection semantics that are easy to leak or mismatch; comments show both legacy and newer RMCM programming paths coexist.
