# Research: sources/bpf-next/drivers/gpu/drm/mxsfb/Makefile

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/mxsfb/Makefile`
- Purpose: Build wiring for the MXSFB DRM drivers.
- Important symbols/config: `mxsfb-y := mxsfb_drv.o mxsfb_kms.o`; `imx-lcdif-y := lcdif_drv.o lcdif_kms.o`; conditional `obj-$(CONFIG_...)` targets expose `mxsfb.o` and `imx-lcdif.o`.
- Dependencies/integration: Mirrors the Kconfig split between legacy MXSFB and LCDIFv3.
- Risks/study notes: Straightforward, but confirms functional decomposition: each driver is split into probe/runtime plumbing and KMS pipeline logic.
