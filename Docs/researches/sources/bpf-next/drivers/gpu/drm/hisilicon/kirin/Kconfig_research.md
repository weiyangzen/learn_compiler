# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/Kconfig

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/Kconfig`
- Purpose: Kconfig entry for Hisilicon Kirin DRM support.
- Important symbols/config: `CONFIG_DRM_HISI_KIRIN` depends on DRM, OF, and ARM64 or COMPILE_TEST; selects KMS helper, GEM DMA helper, client selection, and MIPI DSI.
- Dependencies: kernel Kconfig symbols only.
- Integration role: enables the `kirin-drm` and `dw_drm_dsi` objects built in the sibling Makefile.
- Risks/study notes: help text targets hi6220 specifically despite broader “Kirin series” wording.
