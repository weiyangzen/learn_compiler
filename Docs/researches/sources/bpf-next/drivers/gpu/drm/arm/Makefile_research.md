# Research: sources/bpf-next/drivers/gpu/drm/arm/Makefile

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/Makefile`
- Purpose: build wiring for ARM DRM objects and subdirectories.
- Important symbols/configuration: `hdlcd-y`, `mali-dp-y`, `obj-$(CONFIG_DRM_HDLCD)`, `obj-$(CONFIG_DRM_MALI_DISPLAY)`, `obj-$(CONFIG_DRM_KOMEDA) += display/`.
- Dependencies/integration: `DRM_KOMEDA` is built as the `display/` subtree, while HDLCD and Mali-DP are flat object lists in this directory.
- Risks/study notes: object aggregation order matters for unresolved symbols and link grouping; this file is the bridge between Kconfig selection and the Komeda subtree build.
