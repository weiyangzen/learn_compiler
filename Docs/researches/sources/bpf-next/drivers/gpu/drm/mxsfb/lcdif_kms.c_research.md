# Research: sources/bpf-next/drivers/gpu/drm/mxsfb/lcdif_kms.c

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/mxsfb/lcdif_kms.c`
- Purpose: LCDIFv3 KMS implementation covering CRTC/plane creation, mode validation, register programming, format selection, CSC setup, vblank handling, and atomic enable/disable/update flows.
- Important symbols/config: `lcdif_crtc_state` extends `drm_crtc_state` with `bus_format`/`bus_flags`; `lcdif_yuv2rgb_coeffs` hard-codes CSC matrices for BT.601/709/2020 and limited/full range; key routines are `lcdif_set_formats()`, `lcdif_set_mode()`, `lcdif_enable_controller()`, `lcdif_disable_controller()`, `lcdif_crtc_atomic_check()`, and `lcdif_crtc_atomic_enable()/disable()`. Supported primary formats include RGB565/RGB888/XRGB variants and packed YUV422 formats, linear modifier only.
- Dependencies/integration: Consumes bus format/flag info from first bridge state in the chain, uses `lcdif_regs.h` macros for register programming, and relies on runtime PM and clock control from the driver layer.
- Risks/study notes: Only one primary plane is exposed; unknown bus/pixel formats log errors but do not hard-fail immediately in setters; `pm_runtime_get_sync()`/`clk_set_rate()` return values are not checked in atomic enable; CSC behavior notes document hardware ambiguity between “YUV” and “YCbCr”, which is a key correctness hotspot.
