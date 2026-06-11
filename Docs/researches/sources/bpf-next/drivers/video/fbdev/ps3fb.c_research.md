# Research: sources/bpf-next/drivers/video/fbdev/ps3fb.c

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/ps3fb.c`
- Purpose: PS3 framebuffer driver layered over PS3 hypervisor GPU calls. It manages XDR-backed system-visible framebuffer memory, copies/blits into GPU DDR framebuffer memory, and flips on vblank.
- Important symbols/config:
  - `ps3fb_priv` is the global singleton state: LV1 context/memory handles, mapped `gpu_driver_info`, vblank waitqueue, flip/open counters, blank/kthread state.
  - `ps3fb_par` stores per-fb mode/framebuffer layout: DDR/XDR line sizes, frame sizes, offsets, number of frames.
  - `ps3fb_modedb[]` encodes PS3AV broadcast/full/VESA modes; `FIRST_NATIVE_MODE_INDEX` splits reduced vs full-resolution entries.
  - `ps3fb_find_mode()`, `ps3fb_check_var()`, `ps3fb_set_par()` are the mode-validation/programming core.
  - IOCTLs include generic `FBIOGET_VBLANK`/`FBIO_WAITFORVSYNC` and PS3-specific `PS3FB_IOCTL_*`.
- Dependencies/integration:
  - Depends heavily on PS3 arch APIs: `lv1_gpu_*`, `ps3av_*`, `ps3_system_bus_*`, PS3 IRQ plumbing, and global `ps3fb_videomemory`.
  - Registers as `ps3_system_bus_driver`; exposes a normal `fb_info` plus PS3-specific control path for userland flipping.
  - Uses a helper kthread plus vsync IRQ handler to keep single-buffer console updates synchronized when external flipping is disabled.
- Risks:
  - Global singleton state and global atomics make multi-device assumptions impossible.
  - `ps3fb_wait_for_vsync(u32 crtc)` ignores `crtc`; interrupt handling is effectively tied to head B (`display_head[1]`, `VSYNC_1`).
  - Mode selection and framebuffer offset math are delicate; `full_offset`/`fb_offset`/`pan_offset` correctness is central to visible output.
  - Shutdown/error paths mix many LV1 resources; ordering bugs would be hard to diagnose.
- Study notes:
  - Read `ps3fb_sync_image()` and `ps3fb_sync()` first: they explain the driver’s real data path.
  - Then trace `probe -> fb_find_mode/check_var/set_par -> irq/kthread -> ioctl`.
  - The distinction between XDR “screen buffer” and DDR display memory is the key architectural idea.
