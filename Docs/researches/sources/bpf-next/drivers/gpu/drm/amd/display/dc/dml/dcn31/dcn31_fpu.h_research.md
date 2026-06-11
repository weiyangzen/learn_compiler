# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/dcn31_fpu.h

Source group: `group-001405-52b077ae470b`
Grouped report: `Docs/researches/groups/group-001405-52b077ae470b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/dcn31_fpu.h`
- Purpose: declarations and small constants for the DCN3.1x FPU module.
- Important symbols: default det/compressed-buffer constants for 3.1/3.15/3.16, public helpers for zeroing DCC fractions, updating WM-A SOC latencies, calculating WM/DLG, updating per-variant bounding boxes, estimating non-ODM pixel rate and det segments, and `dcn31x_populate_dml_pipes_from_context()`.
- Dependencies: uses many external display/DML struct types and an enum `dc_validate_mode`.
- Integration role: header aggregates the callable FPU-side surface for several closely related ASIC variants.
- Risks: mixed ownership in one header makes variant boundaries easy to blur; callers must select the right variant entry point themselves.
- Study notes: the constants here are not just defaults; they directly influence buffer sizing decisions in the `.c` SoC/IP tables.
