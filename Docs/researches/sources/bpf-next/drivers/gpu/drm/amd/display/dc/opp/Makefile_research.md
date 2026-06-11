# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/Makefile

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/Makefile`
- Purpose: Kbuild fragment that selects which OPP generation objects are linked into the AMD display driver.
- Important symbols/configuration: guarded by `CONFIG_DRM_AMD_DC_FP`; defines `OPP_DCN10`, `OPP_DCN20`, `OPP_DCN35`, converts them into `AMD_DAL_OPP_*`, then appends to `AMD_DISPLAY_FILES`.
- Dependencies: relies on top-level build variables `AMDDALPATH` and `AMD_DISPLAY_FILES`.
- Integration role: this is the build-time switchboard for the OPP subcomponent; if a generation is absent here, its implementation is unreachable regardless of source presence.
- Risks: only DCN10/DCN20/DCN35 OPP objects are listed in this subset, so newer OPP variants would need separate wiring elsewhere. Build failures or missing runtime support can come from manifest drift here, not just code bugs.
- Study notes: useful first stop when checking whether a generation-specific OPP file is expected to compile on a given kernel config.
