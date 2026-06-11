# Research: sources/bpf-next/drivers/gpu/drm/tegra/plane.h

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/plane.h`
- Purpose: plane object/state definitions and shared APIs.
- Important symbols: `struct tegra_plane`, `struct tegra_cursor`, `struct tegra_plane_state`, blending state struct, conversion helpers, and declarations for prepare/cleanup/state-add/format helpers.
- Dependencies/integration: plane state stores pinned mappings and resolved IOVAs for up to 3 planes, plus decoded tiling/format/bandwidth fields consumed by display update paths.
- Risks/study notes: `total_peak_memory_bandwidth` exists in state but is not populated in visible code, suggesting aggregation happens elsewhere or is pending.
