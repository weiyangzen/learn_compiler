# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn35/dcn35_fpu.h

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn35/dcn35_fpu.h`
Public declarations for the DCN35 FPU helpers: WM table build, bounding-box update, pipe population, and z-state decision. The header’s role is straightforward integration glue between DC core code and the DML-facing policy layer. Study it mainly as the index of supported DCN35 hooks; the stubbed WM builder is the obvious risk surface.
