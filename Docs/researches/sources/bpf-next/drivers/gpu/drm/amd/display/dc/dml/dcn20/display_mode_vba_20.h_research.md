# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20.h

Source group: `group-001399-aa16f9bf7f5f`
Grouped report: `Docs/researches/groups/group-001399-aa16f9bf7f5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20.h`

- Purpose: minimal public header for the DCN2.0 VBA solver implementation.
- Exposed API:
  - `dml20_recalculate(struct display_mode_lib *mode_lib);`
  - `dml20_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`
- Dependencies/integration:
  - Assumes `struct display_mode_lib` is already declared by including code before or through transitive headers.
  - Used as the interface boundary between the DML caller and the large implementation in `display_mode_vba_20.c`.
- Risks/study notes:
  - The header exposes only top-level entry points; all meaningful data exchange happens through mutation of `mode_lib->vba`, so understanding the ABI requires the struct definition from surrounding DML headers.
  - No inline docs or type includes are present here; callers must know which path they need: lightweight recompute vs full mode/system validation.
