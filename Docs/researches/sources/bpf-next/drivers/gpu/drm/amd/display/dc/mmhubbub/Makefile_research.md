# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/Makefile

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/Makefile`
- Purpose: adds MMHUBBUB generation-specific object files into `AMD_DISPLAY_FILES`.
- Key symbols/config: conditionally builds DCN20/DCN32/DCN35 under `CONFIG_DRM_AMD_DC_FP`; DCN42 is appended unconditionally in this file.
- Dependencies: relies on `AMDDALPATH` and higher-level build logic that consumes `AMD_DISPLAY_FILES`.
- Integration/risk/study notes: build selection is per-display-generation. The unconditional DCN42 stanza stands out versus the FP-guarded older generations, which may reflect new baseline support or simply this subset’s current Kbuild policy.
