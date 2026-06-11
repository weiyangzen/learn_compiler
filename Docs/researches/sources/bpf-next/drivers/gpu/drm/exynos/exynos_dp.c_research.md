# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_dp.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_dp.c`
Purpose: Exynos-specific wrapper around the generic Analogix DP bridge driver. It wires Exynos DRM encoder/clock control and optional panel/bridge discovery into Analogix DP platform callbacks.
Important symbols/config: `struct exynos_dp_device`, platform callbacks `exynos_dp_poweron/poweroff`, `exynos_dp_get_modes`, `exynos_dp_bridge_attach`, bind/unbind flow, DT parsing via `of_get_videomode` and `drm_of_find_panel_or_bridge`, and runtime PM hooks forwarding to `analogix_dp_suspend/resume`. Dependencies are DRM bridge/panel/of helpers, `analogix_dp_*` APIs, and Exynos CRTC clock-enable helpers.
Integration role: contributes an Exynos encoder/bridge component when `CONFIG_DRM_EXYNOS_DP` is enabled; it delegates low-level DP transport to the Analogix driver while keeping Exynos-specific topology/clock integration local. Risks/study notes: connector creation is skipped when a downstream bridge exists; the probe path intentionally reuses `drvdata` only until component setup, because Analogix later takes over device-private ownership.
