# Research: sources/bpf-next/drivers/gpu/drm/tegra/hub.h

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/hub.h`
- Purpose: shared data structures and APIs for display hub/windowgroup/shared-plane support.
- Important symbols: `struct tegra_windowgroup`, `struct tegra_shared_plane`, `struct tegra_display_hub_soc`, `struct tegra_display_hub`, `struct tegra_display_hub_state`, and exported prepare/cleanup/atomic helpers.
- Dependencies/integration: referenced by display hub and plane creation/commit code; also exposes a couple of hub register definitions.
- Risks/study notes: `parent` in `tegra_windowgroup` can be NULL for orphaned groups, and callers explicitly handle that. Hub state stores chosen `dc`, `clk`, and target `rate` for commit-time clock routing.
