# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/Makefile

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/Makefile`
- Purpose: conditionally adds HPO DisplayPort encoder objects to the AMD display build.
- Important symbols/configuration: all additions are gated by `CONFIG_DRM_AMD_DC_FP`; DCN31 contributes both stream and link encoder objects, DCN32/DCN42 only link encoders in this subset.
- Dependencies: relies on `AMDDALPATH` and `AMD_DISPLAY_FILES`.
- Integration role: controls per-generation HPO object inclusion.
- Risks/study notes: `AMD_DAL_HPO_DCN30` is appended but `HPO_DCN30` is not defined in this file, so its value must come from included make context.
