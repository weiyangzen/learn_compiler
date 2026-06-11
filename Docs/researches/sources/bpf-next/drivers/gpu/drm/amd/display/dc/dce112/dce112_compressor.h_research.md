# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.h

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.h`
- Purpose: public declarations for the DCE112 compressor object and its FBC/LPT APIs.
- Important symbols: `TO_DCE112_COMPRESSOR`, `struct dce112_compressor_reg_offsets`, `struct dce112_compressor`, and all `dce112_compressor_*` functions.
- Dependencies: base compressor definition from `../inc/compressor.h`.
- Integration role: interface used by resource-management code to create, control, and destroy FBC/LPT support.
- Risks: base object contains many required fields/options not documented here; callers must initialize broader compressor state correctly.
- Study notes: the wrapper struct only adds register offsets, so most state lives in the inherited `struct compressor`.
