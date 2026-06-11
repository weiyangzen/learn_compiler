# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/Makefile

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/Makefile`
- Purpose: build manifest for Kirin DRM.
- Important symbols/config: `kirin-drm-y := kirin_drm_drv.o kirin_drm_ade.o`; `obj-$(CONFIG_DRM_HISI_KIRIN)` also adds `dw_drm_dsi.o`.
- Dependencies: `CONFIG_DRM_HISI_KIRIN`.
- Integration role: shows architecture split between DRM master/ADE display engine and a separate DesignWare DSI host component.
- Risks/study notes: DSI object is built under the same config but is componentized at runtime, not linked into `kirin-drm.o` directly.
