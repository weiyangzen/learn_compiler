# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_apg.h

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_apg.h`
- Purpose: Declares the APG object, callbacks, and register metadata for DCN31.
- Important symbols: `APG_DCN31_REG_LIST`, `DCN31_APG_MASK_SH_LIST`, `struct apg`, `struct apg_funcs`, `struct dcn31_apg`, and `apg31_construct()`.
- Dependencies/integration: Self-contains a small APG abstraction instead of including a shared APG base header in the shown subset.
- Risks/study notes: The include guard typo uses `AGP` instead of `APG`, but consistently. The base API exposes `setup_hdmi_audio`, yet the shown DCN31 implementation only fills DP-centric hooks.
