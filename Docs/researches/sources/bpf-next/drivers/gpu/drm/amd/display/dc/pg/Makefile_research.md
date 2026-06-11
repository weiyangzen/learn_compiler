# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/pg/Makefile

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/pg/Makefile`
- Purpose: build manifest for display power-gating (`pg`) sources.
- Important symbols/configuration: `CONFIG_DRM_AMD_DC_FP` gates the entire block; `PG_DCN35`, `PG_DCN42`, `AMD_DAL_PG_DCN35`, `AMD_DAL_PG_DCN42`, `AMD_DISPLAY_FILES`.
- Dependencies: assumes `AMDDALPATH` and the top-level AMD display build machinery.
- Integration role: adds only DCN3.5 and DCN4.2 PG control objects to the display build, so PG support is generation-selective in this subset.
- Risks/study notes: there is no visible PG object for older generations here; if a new PG controller is added, this Makefile is a required integration point.
