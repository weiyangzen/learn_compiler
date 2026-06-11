# Research: sources/bpf-next/drivers/gpu/drm/xe/Kconfig

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/Kconfig`
- Purpose: top-level build/config entry points for the Intel Xe DRM driver, its display path, GPU SVM, DP tunnel support, force-probe behavior, and debug/profile submenus.
- Important symbols/configuration: `DRM_XE`, `DRM_XE_DISPLAY`, `DRM_XE_DP_TUNNEL`, `DRM_XE_GPUSVM`, `DRM_XE_PAGEMAP`, `DRM_XE_FORCE_PROBE`, plus included `Kconfig.debug` and `Kconfig.profile`.
- Dependencies/integration: declares a large set of hard dependencies/selects across DRM, ACPI, TTM, scheduler, display helpers, and optional subsystems; this file is the feature gate for most of the `xe/` tree.
- Risks/study notes: `PAGE_SIZE_4KB || COMPILE_TEST || BROKEN` is a strong platform constraint; `DRM_XE_DISPLAY` depends on `DRM_XE=m`, so display support is only exposed for modular xe builds in this config fragment.
