# Research: sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm_drv.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm_drv.c`
- Purpose: Hyper-V driver bootstrap across both PCI stub probing and real VMBus device probing, including VRAM allocation/mapping and suspend/resume.
- Important symbols/config: PCI driver is effectively a Gen1 compatibility stub; main path is `hyperv_vmbus_probe()` which connects to VSP, allocates MMIO VRAM, updates VRAM GPA, initializes KMS, and registers DRM.
- Dependencies: Hyper-V VMBus APIs, aperture helpers, DRM shmem/fbdev helpers, local protocol/modeset modules.
- Integration role: central lifecycle manager for the synthetic video device.
- Risks/study notes: failing to update VRAM location is downgraded to warning; suspend closes VMBus after DRM suspend, resume reconnects and re-advertises VRAM; cleanup assumes `hv_get_drvdata()` returns a DRM device pointer.
