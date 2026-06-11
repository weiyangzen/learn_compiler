# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_surfacedefs.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_surfacedefs.h`
Purpose: static surface-format metadata table for SVGA 3D formats. It classifies formats and describes block geometry, bytes-per-block, and per-channel bit widths/offsets.

Important symbols/configuration: `SVGA3dBlockDesc` is a large compositional bitmask taxonomy for color/depth/compression/YUV/typed-ness. `SVGA3dSurfaceDesc` describes one format. `g_SVGA3dSurfaceDescs[]` is the actual lookup table mapping `SVGA3dSurfaceFormat` values to structural metadata.

Dependencies/integration: depends on `svga3d_types.h`; likely used by vmwgfx code for format validation, pitch/block math, conversions, and capability checks. The table mirrors the enum numbering in `SVGA3dSurfaceFormat`.

Risks/study notes: table/index synchronization with `SVGA3dSurfaceFormat` is critical. Any enum insertion requires table maintenance in lockstep. Because many entries encode compressed, typeless, and planar formats, bugs here would propagate into size calculations and DMA bounds.
