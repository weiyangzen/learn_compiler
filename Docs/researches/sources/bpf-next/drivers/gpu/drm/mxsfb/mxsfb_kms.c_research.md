# Research: sources/bpf-next/drivers/gpu/drm/mxsfb/mxsfb_kms.c

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/mxsfb/mxsfb_kms.c`
- Purpose: Legacy MXSFB KMS pipeline implementation for CRTC, planes, optional overlay, page updates, CRC support, mode programming, and controller reset/enable/disable sequencing.
- Important symbols/config: `mxsfb_set_formats()` programs controller word length and byte packaging for RGB565/XRGB8888; `mxsfb_set_mode()` programs classic `VDCTRL*` timing registers; `mxsfb_enable_controller()` enables clocks, outstanding AXI requests, sync signals, underflow recovery, and `CTRL_RUN`; overlay path uses `LCDC_AS_*` registers and contains a documented 64-byte address offset hack. Primary plane supports RGB565/XRGB8888 only; overlay adds ARGB/XRGB 4444/1555/8888 and RGB565.
- Dependencies/integration: Consumes bridge state or connector display info for bus format and bus flags; uses `mxsfb_devdata` to abstract IP version differences; optional CRC hooks are enabled only when `has_crc32` is true.
- Risks/study notes: Several behaviors are empirical rather than fully specified, especially underflow recovery and overlay DMA `+64` workaround; runtime code often assumes successful PM and clock operations; bus format fallback to RGB888 is permissive and may mask bridge driver deficiencies.
