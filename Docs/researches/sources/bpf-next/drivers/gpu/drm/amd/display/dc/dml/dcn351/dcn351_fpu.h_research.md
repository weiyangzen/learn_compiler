# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn351/dcn351_fpu.h

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn351/dcn351_fpu.h`
Header for DCN351’s three exported FPU hooks: bounding-box update, DML pipe population, and z-state decision. It mirrors the DCN35 surface but omits the WM-table function, reflecting the smaller visible feature set here. The study value is mostly in comparing its API parity with DCN35 to spot behavioral forks.
