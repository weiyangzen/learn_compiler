# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/Makefile

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/Makefile`
- Purpose: builds MPC generation-specific objects into `AMD_DISPLAY_FILES`.
- Key symbols/config: DCN10/DCN20/DCN30/DCN32/DCN401/DCN42 object lists, all guarded by `CONFIG_DRM_AMD_DC_FP`.
- Dependencies: same build-variable pattern as other AMD DC subdirectories.
- Integration/risk/study notes: MPC is structured as per-generation implementations behind a shared abstraction, so build selection mirrors ASIC family support.
