# Research: sources/bpf-next/drivers/gpu/drm/meson/Kconfig

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/Kconfig`
Purpose: Kconfig entry points for Amlogic Meson DRM core and optional Synopsys HDMI/MIPI DSI bridges. Important symbols/configuration: `DRM_MESON`, `DRM_MESON_DW_HDMI`, `DRM_MESON_DW_MIPI_DSI`, their dependencies, and selected helper subsystems like `MESON_CANVAS`, `DRM_GEM_DMA_HELPER`, and `CEC_CORE`. Dependencies: ARM/ARM64 or COMPILE_TEST plus OF/DRM; optional child drivers depend on `DRM_MESON`. Integration role: controls which Meson display pieces build and which helper frameworks are pulled in. Risks/study notes: both bridge options default `y` when `DRM_MESON=y`, so distro configs may pick them up automatically.
