# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-cpmem.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-cpmem.c`
- Programs CPMEM channel parameter RAM: bitfield read/write helpers, format selection, buffer/stride/UV offset setup, rotation, interlaced scan handling, and debug dump support.
- Core interfaces are `ipu_cpmem_set_fmt()`, `ipu_cpmem_set_image()`, `ipu_cpmem_set_buffer()`, `ipu_cpmem_set_rotation()`, and `ipu_cpmem_set_yuv_planar_full()`. `v4l2_pix_fmt_to_drm_fourcc()` normalizes V4L2 memory formats into the DRM-style format handling used here.
- Integration role is low-level DMA descriptor programming for the rest of the IPU stack, especially `ipu-image-convert.c`. Risks/study notes: bitfield helper masks use `(1 << size) - 1`, so adding 32-bit-wide fields would be unsafe; `ipu_cpmem_set_image()` calls `ipu_cpmem_set_fmt()` but does not check its return value, so unsupported formats can leak into later offset logic.
