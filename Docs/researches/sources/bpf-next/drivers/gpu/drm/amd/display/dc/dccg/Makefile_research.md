# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/Makefile

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/Makefile`
- Purpose: build manifest for the DCCG subcomponent, conditionally adding per-ASIC source objects when `CONFIG_DRM_AMD_DC_FP` is enabled.
- Important symbols/config: per-generation variables like `DCCG_DCN20`, `DCCG_DCN21`, `DCCG_DCN401`, `DCCG_DCN42`, assembled into `AMD_DISPLAY_FILES` via `$(AMDDALPATH)/dc/dccg/...`.
- Dependencies/integration/risk: integrates the right DCCG implementation files into the broader AMD DAL build. Study note: manifest order mirrors ASIC version growth and shows no object for some headers-only variants.
