# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/Kconfig

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/Kconfig`
- Purpose: top-level Kconfig aggregator for Hisilicon DRM subdrivers.
- Important symbols/configuration: `source` entries for `hibmc` and `kirin`.
- Dependencies/integration: purely build-structure wiring; no standalone config symbol here.
- Risks: ordering matters only for organization.
- Study notes: confirms this directory is a subtree container, not a driver itself.
