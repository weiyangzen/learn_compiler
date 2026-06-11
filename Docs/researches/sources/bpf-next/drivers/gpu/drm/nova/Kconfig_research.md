# Research: sources/bpf-next/drivers/gpu/drm/nova/Kconfig

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nova/Kconfig`
- Purpose: Kconfig entry for the experimental Rust-based Nova DRM driver.
- Important symbols/deps: `config DRM_NOVA` depends on `64BIT`, built-in DRM, PCI, Rust; selects `AUXILIARY_BUS` and `NOVA_CORE`.
- Integration/risk/study notes: help text explicitly says work-in-progress and GSP-based only. Build is disabled by default.
