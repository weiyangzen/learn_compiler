# Research: sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_plane.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_plane.c`
- Purpose: plane implementation for HLCDC/XLCDC including format mapping, rotation/scaling math, DMA descriptor management, discard-area optimization, AHB routing, and per-plane atomic update.
- Important symbols: `struct atmel_hlcdc_plane_state`; format tables `atmel_hlcdc_plane_rgb_formats` / `_rgb_and_yuv_formats`; scaler setup variants for HLCDC vs XLCDC; `atmel_hlcdc_plane_atomic_check()` computes offsets/strides for rotation and validates scaling limits; ops tables `atmel_hlcdc_ops` and `atmel_xlcdc_ops`.
- Dependencies: DMA pool, DRM atomic/framebuffer/GEM DMA helpers, hardware abstractions from `atmel_hlcdc_dc.h`.
- Integration role: owns most per-layer programming and bridges generic DRM plane state to hardware DMA/scaler/color-conversion registers.
- Risks: discard-area detection is explicitly simplistic and only picks one largest opaque overlay; scaling with alpha-capable formats is restricted; DMA descriptors are duplicated per plane state, so memory/resource correctness depends on reset/destroy paths staying paired.
- Study notes: rotation math rewrites buffer offsets plus `xstride`/`pstride`; XLCDC scaling uses separate luma/chroma factors and special halving for subsampled YUV.
