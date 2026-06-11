# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/Makefile

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/Makefile`
- Purpose: Kbuild fragment that enumerates generation-specific OPTC timing-generator objects for the AMD display pipeline.
- Important symbols/configuration: under `CONFIG_DRM_AMD_DC_FP`, adds `dcn10`, `dcn20`, `dcn201`, `dcn30`, `dcn301`, `dcn31`, `dcn314`, `dcn32`, `dcn35`, `dcn401`, `dcn42` object files via `AMD_DAL_OPTC_*` into `AMD_DISPLAY_FILES`.
- Dependencies: top-level `AMDDALPATH`, `AMD_DISPLAY_FILES`.
- Integration role: this is the build manifest for the timing-generator family; it exposes the driver’s strong per-generation split for OPTC logic.
- Risks: missing or stale entries here will suppress a generation entirely even if source files exist. Blank separator blocks make the file slightly noisy but functionally harmless.
- Study notes: unlike the OPP Makefile, this one already carries a longer hardware lineage up through DCN42.
