# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/Makefile

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/Makefile`
- Purpose: build manifest for DAL resource-pool implementations across DCE and DCN generations.
- Important symbols/configuration: per-generation variables like `RESOURCE_DCN31`, `RESOURCE_DCN42`; `CONFIG_DRM_AMD_DC_FP` gates DCN resource builds; `CFLAGS_...dcn42_resource_fpu.o` applies FPU-specific compile flags.
- Dependencies: top-level AMD display build system variables such as `AMDDALPATH`, `AMD_DISPLAY_FILES`, `CC_FLAGS_FPU`, `CC_FLAGS_NO_FPU`.
- Integration role: this is the generation-selection layer that decides which resource-pool implementations are compiled into the driver.
- Risks/study notes: DCN4.2 is the only visible resource target with a separate `_fpu` object and explicit flag overrides, so adding or moving FPU-heavy code requires synchronized Makefile changes.
