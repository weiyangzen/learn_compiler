# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_plane.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_plane.h`
- Purpose: minimal internal header exposing `exynos_plane_init()` to other Exynos display blocks.
- Integration role: lets CRTC/output drivers such as VIDI and Mixer create planes using shared initialization logic and capability/property setup from `exynos_drm_plane.c`.
- Dependencies: requires `struct drm_device`, `struct exynos_drm_plane`, and `struct exynos_drm_plane_config` definitions from other included headers at call sites.
- Study note: this header is intentionally thin; the real API surface and behavior live in the `.c` file and the plane/state/config structs defined elsewhere.
