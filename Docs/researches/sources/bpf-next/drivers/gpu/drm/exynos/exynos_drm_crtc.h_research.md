# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_crtc.h

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_crtc.h`
- Public CRTC-facing header for the Exynos DRM subset: exposes creation, lookup, possible-CRTC assignment, TE handling, and page-flip event handoff.
- It depends on shared types from `exynos_drm_drv.h`, especially `struct exynos_drm_crtc`, `enum exynos_drm_output_type`, and the callback contract implemented by display-controller backends.
- Study notes: this file is intentionally thin; most semantics live in `exynos_drm_drv.h` for types and `exynos_drm_crtc.c` for lifecycle/event behavior.
