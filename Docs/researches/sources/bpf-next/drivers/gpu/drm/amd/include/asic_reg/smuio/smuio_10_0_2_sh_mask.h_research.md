# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_10_0_2_sh_mask.h

Source group: `group-001548-57ce5d65e466`
Grouped report: `Docs/researches/groups/group-001548-57ce5d65e466_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_10_0_2_sh_mask.h`
Purpose: SMUIO 10.0.2 bitfield layout header. It supplies `__SHIFT` and `__MASK` macros for the offsets defined in the companion 10.0.2 offset header.

Important symbols/configuration: `SMUIO_MCM_CONFIG` describes die/package/socket identity bits; `IP_DISCOVERY_VERSION` and `IO_SMUIO_PINSTRAP` expose discovery/pinstrap state; `SCRATCH_REGISTER0`..`7` are full-width scratchpads. Reset/power fields include `SMUIO_MP_RESET_INTR`, `SMUIO_SOC_HALT`, and `SMUIO_GFX_MISC_CNTL`. CCX/power timing fields cover PWROK gap cycles and 64-bit golden TSC values split into upper/lower registers. `PWR_VIRT_RESET_REQ`, display timer control/global control, and `PWR_IH_CONTROL` define timer/interrupt behavior. `SMUSVI0_TEL_PLANE0` and `SMUSVI0_PLANE0_CURRENTVID` expose SVI telemetry and VID state.

Dependencies and integration role: designed to be consumed with `smuio_10_0_2_offset.h`; offset macros locate registers, these macros describe field extraction/insertion. Together they form a generated hardware interface layer for SMUIO register programming.

Risks: same incomplete include-guard pattern as the offset header, so multiple inclusion is not protected. Field widths are sometimes narrow inside 32-bit registers (`0x00FFFFFFL`, `0x01FFFFFFL`, top-byte VID fields), so incorrect sign/width assumptions in callers are easy mistakes. Timer control registers also have adjacent enable/disable/mask/ack bits that should be handled carefully.

Study notes: this file is much smaller than the SMU 8.0 mask header, so it is a good entry point for understanding AMD’s generated register-header conventions: register comment, then paired shift/mask macros, usually one per field.
