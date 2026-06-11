# Research: sources/bpf-next/drivers/gpu/drm/tegra/plane.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/plane.c`
- Purpose: common Tegra plane infrastructure: DRM plane funcs/state management, framebuffer pin/unpin, format translation, memory-bandwidth estimation, legacy transparency setup, and interconnect-path acquisition.
- Important symbols: `tegra_plane_prepare_fb()/cleanup_fb()`, `tegra_plane_state_add()`, `tegra_plane_format()`, `tegra_plane_format_is_yuv()`, `tegra_plane_setup_legacy_state()`, `tegra_plane_interconnect_init()`, `tegra_plane_funcs`.
- Dependencies/integration: bridges DRM atomic helpers, Tegra BO pinning through host1x, display-controller SoC capabilities, ICC/interconnect APIs, and legacy DC window format encodings.
- Risks/study notes: display pinning requires contiguous memory when there is no shared IOMMU group; multi-chunk mappings are rejected for display scanout. Bandwidth math is approximate and converted to ICC units; tiled-memory x2 penalty for some SoCs is encoded here. Format conversion is a critical compatibility table and includes byte-swap handling for packed YUV variants.
- Study focus: legacy opacity/transparency logic only applies to old hardware semantics and pulls sibling planes into atomic state when z-order/transparency changes.
