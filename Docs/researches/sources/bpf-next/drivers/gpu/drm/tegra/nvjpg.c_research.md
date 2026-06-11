# Research: sources/bpf-next/drivers/gpu/drm/tegra/nvjpg.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/nvjpg.c`
- Purpose: simpler Falcon-backed NVJPG engine driver with runtime-PM boot and DRM client registration.
- Important symbols: `nvjpg_load_falcon_firmware()`, runtime PM callbacks, `nvjpg_init()/exit()`, `nvjpg_can_use_memory_ctx()`, probe/remove.
- Dependencies/integration: uses the same Falcon firmware loading pattern as NVDEC, but no host1x channel/syncpoint is allocated and client ops are minimal.
- Risks/study notes: `can_use_memory_ctx` always reports false, unlike NVDEC. Runtime suspend only disables the clock; there is no explicit channel stop or reset path visible here, reflecting the simpler integration.
