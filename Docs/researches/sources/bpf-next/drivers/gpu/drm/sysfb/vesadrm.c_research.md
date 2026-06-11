# Research: sources/bpf-next/drivers/gpu/drm/sysfb/vesadrm.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sysfb/vesadrm.c`
Purpose: VESA framebuffer DRM wrapper with special handling for indexed/paletted modes and legacy hardware palette programming.

- Important symbols: `vesadrm_get_format_si()` maps `screen_info` formats including `DRM_FORMAT_C8`; device state carries either VGA DAC or x86_32 protected-mode interface palette writer; `vesadrm_primary_plane_helper_atomic_check()` rewrites CRTC output format to `RGB332` when emulating XRGB8888 on C8 hardware and marks color management dirty; `vesadrm_crtc_helper_atomic_flush()` reloads palette/gamma tables after format or LUT changes; `vesadrm_device_create()` builds the fixed KMS stack and enables gamma/palette support when hardware writes are possible.
- Dependencies: sysfb helpers, VESA/screen_info helpers, VGA I/O, optional x86_32 VESA PMI.
- Integration role: firmware fallback for VBE systems, with more palette logic than the other sysfb drivers.
- Risks/study notes: indexed-mode emulation is stateful because the hardware palette is repurposed; if non-VGA hardware lacks a writable palette, indexed colors may be wrong and only a warning is emitted.
