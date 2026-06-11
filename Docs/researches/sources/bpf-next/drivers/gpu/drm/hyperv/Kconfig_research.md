# Research: sources/bpf-next/drivers/gpu/drm/hyperv/Kconfig

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hyperv/Kconfig`
- Purpose: Kconfig entry for the Hyper-V synthetic video DRM driver.
- Important symbols/config: `CONFIG_DRM_HYPERV` depends on DRM, PCI, and `HYPERV_VMBUS`; selects GEM shmem helper and KMS helper.
- Dependencies: kernel Kconfig only.
- Integration role: enables build of `hyperv_drm.o`.
- Risks/study notes: help explicitly recommends disabling the older framebuffer driver to make DRM the default.
