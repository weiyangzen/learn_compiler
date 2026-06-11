# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_vidi.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_vidi.h`
- Purpose: internal feature-gated declaration for the VIDI ioctl entrypoint.
- Important symbols: `vidi_connection_ioctl()` is available only under `CONFIG_DRM_EXYNOS_VIDI`; otherwise it is defined as `NULL` for ioctl table wiring.
- Integration role: keeps callers buildable regardless of VIDI configuration while exposing the optional userspace hotplug/EDID injection hook.
- Study note: this header is ABI-relevant to Exynos DRM ioctl dispatch but contains no implementation details.
