# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nv_accel.c

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_accel.c`
- Purpose: hardware acceleration engine for `nvidiafb`, centered on DMA push-buffer command submission for blits, fills, mono expansion, synchronization, and graphics object reset.
- Important symbols: lockup handling `nvidiafb_safe_mode()`, sync primitives `NVFlush()`, `NVSync()`, DMA ring helpers `NVDmaKickoff()`, `NVDmaWait()`, state setters `NVSetPattern()`, `NVSetRopSolid()`, `NVSetClippingRectangle()`, initialization `NVResetGraphics()`, exported fb hooks `nvidiafb_copyarea/fillrect/imageblit/sync`.
- Dependencies: heavy reliance on `nv_local.h` DMA macros, `nv_dma.h` method offsets/formats, `struct nvidia_par` DMA bookkeeping fields, and generic `cfb_*` fallbacks.
- Integration role: enabled from `nvidia.c:nvidiafb_set_par()` when `var.accel_flags` is set. It programs object state once, then services framebuffer ops by writing DMA methods into VRAM-backed command space.
- Risks: busy-wait loops use very large countdowns and only fail into “safe mode” after potential stalls; fallback behavior changes `pixmap.scan_align` and disables accel after lockup; `NVCopyROP` arrays are declared size 16 but visibly initialize only copy/invert slots, so valid `rop` assumptions matter; mono expansion depends on bit-reversal/endian helpers and exact padding.
- Study notes: `NVResetGraphics()` is the anchor for understanding command object setup; command submission flows through `NVDmaStart/NVDmaNext`; lockup mitigation is intentionally coarse and favors falling back to software rendering.
