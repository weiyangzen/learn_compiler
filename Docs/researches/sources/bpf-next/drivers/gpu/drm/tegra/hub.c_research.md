# Research: sources/bpf-next/drivers/gpu/drm/tegra/hub.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/hub.c`
- Purpose: Tegra display hub and shared-plane support for newer SoCs, including windowgroup ownership/reset management, shared-plane atomic programming, hub-wide atomic private state, and hub clock-parent selection.
- Important symbols: windowgroup enable/disable helpers, `tegra_shared_plane_atomic_check()/update()/disable()`, scaler coefficient loader, `tegra_shared_plane_create()`, hub private state helpers, `tegra_display_hub_atomic_check()/commit()`, runtime PM/probe/remove.
- Dependencies/integration: depends heavily on `dc.h`/`plane.h`, host1x runtime, reset/clock management, DRM atomic private objects, and Tegra-specific windowgroup registers. Shared planes are exposed as DRM universal planes.
- Risks/study notes: ownership transfer across heads is stateful and can warn if hardware owner and software attachment diverge. Atomic update contains substantial format/tiling/scaling programming and 64-bit address handling for Tegra194 GPU-sector-layout swizzle via bit 39. There is a visible likely coordinate quirk: `DC_WINBUF_CROPPED_POINT` packs `OFFSET_X(src_y)` and `OFFSET_Y(src_x)`, worth cross-checking against hardware docs.
- Study focus: windowgroup/usecount logic and hub clock-parent selection are the architectural parts; scaler coefficient programming and plane update path are the hardware-heavy parts.
