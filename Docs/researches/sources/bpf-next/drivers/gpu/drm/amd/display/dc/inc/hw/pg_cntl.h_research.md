# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/pg_cntl.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/pg_cntl.h`
- Purpose: power-gating control interface for display hardware resources.
- Important symbols: `pg_cntl`, per-pipe and global enable tracking arrays, and `pg_cntl_funcs` for DSC, HUBP/DPP, HPO, clocks, MPCC, OPP, OPTC, DWB, memory, and DIO gating.
- Dependencies/integration: includes `dc.h`, `dc_types.h`, `hw_shared.h`; uses `MAX_PIPES` and enum sizes defined elsewhere.
- Risks/study notes: state is duplicated in software arrays and hardware, so drift is a risk; function granularity suggests per-resource power transitions can happen independently and must match current topology.
