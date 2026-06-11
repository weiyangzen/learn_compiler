# Research: sources/bpf-next/drivers/gpu/drm/imx/ipuv3/ipuv3-plane.h

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/ipuv3-plane.h`
- Purpose: public IPUv3 plane structure and helper declarations.
- Important symbols/config: `struct ipu_plane` holds IPU block handles plus `dma`, `dp_flow`, and `disabling`; exports init, IRQ lookup, disable, deferred-disable, and pending-update helpers.
- Dependencies: DRM and IPUv3 opaque types.
- Integration role: shared interface between CRTC code, master atomic commit logic, and plane implementation.
- Risks: `ipu_plane_mode_set()` is declared but not implemented in the visible subset, so this header preserves some legacy API surface.
- Study note: `disabling` is central to the deferred plane-disable model used by `imx-drm-core.c`.
