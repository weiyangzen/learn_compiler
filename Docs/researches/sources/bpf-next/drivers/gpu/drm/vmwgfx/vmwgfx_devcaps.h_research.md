# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_devcaps.h

Source group: `group-001826-ab0c511ee667`
Grouped report: `Docs/researches/groups/group-001826-ab0c511ee667_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_devcaps.h`
- Purpose: exposes the small public API for initializing, sizing, copying, and querying cached device capabilities.
- Important symbols:
  - `vmw_devcaps_create()`, `vmw_devcaps_destroy()`, `vmw_devcaps_size()`, `vmw_devcaps_copy()`.
  - `vmw_devcap_get()`: inline accessor that returns cached cap values only when `SVGA_CAP_GBOBJECTS` is enabled.
- Dependencies:
  - Includes `vmwgfx_drv.h` for `struct vmw_private` and `device_include/svga_reg.h` for capability register constants.
- Integration role:
  - Thin interface layer consumed during probe/init and feature detection, especially shader-model selection in the driver core.
- Risks:
  - `vmw_devcap_get()` does no bounds checking on `devcap`; callers must only pass valid `SVGA3D_DEVCAP_*` indices.
- Study notes:
  - This header is intentionally narrow; most policy lives in `vmwgfx_devcaps.c`, while call sites only need the inline getter and lifecycle API.
