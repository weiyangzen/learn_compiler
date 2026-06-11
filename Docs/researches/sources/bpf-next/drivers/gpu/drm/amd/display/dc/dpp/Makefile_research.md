# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/Makefile

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/Makefile`
- Purpose: build manifest for the DC `dpp` subcomponent.
- Important symbols/configuration: guarded by `CONFIG_DRM_AMD_DC_FP`; defines per-generation object lists (`DPP_DCN10`, `DPP_DCN20`, `DPP_DCN32`, `DPP_DCN35`, `DPP_DCN401`, `DPP_DCN42`, etc.) and appends them into `AMD_DISPLAY_FILES`.
- Dependencies: expects `AMDDALPATH` and the kernel build system to resolve the prefixed object paths.
- Integration role: this is the source-to-object selection point deciding which DPP implementations are compiled for AMD DC.
- Risks: generation coverage is manual; missing an object in these lists silently drops functionality from the final build.
- Study notes: useful for understanding which DPP backends coexist and which files are generation-specific siblings.
