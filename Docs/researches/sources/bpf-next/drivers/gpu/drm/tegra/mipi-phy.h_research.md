# Research: sources/bpf-next/drivers/gpu/drm/tegra/mipi-phy.h

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/mipi-phy.h`
- Purpose: D-PHY timing struct and helper declarations.
- Important symbols: `struct mipi_dphy_timing` with all global timing parameters, plus the two helper prototypes.
- Dependencies/integration: shared contract for any caller generating or validating D-PHY timings.
- Risks/study notes: comments say all values are nanoseconds; callers must convert from UI/bitrate correctly before using the helpers.
