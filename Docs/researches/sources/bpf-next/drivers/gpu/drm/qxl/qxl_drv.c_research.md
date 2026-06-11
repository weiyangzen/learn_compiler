# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_drv.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_drv.c`
- PCI/DRM driver entrypoint for QXL, including probe/remove, power management, ioctl table registration, and module parameters.
- Important symbols: `qxl_pci_probe()`, `qxl_pci_remove()`, `qxl_drm_freeze()/resume()`, `qxl_pm_ops`, `qxl_ioctls`, module params `modeset` and `num_heads`.
- Dependencies: PCI/VGA arbitration, DRM fbdev/atomic helpers, KMS init from `qxl_display.c`, hardware init from `qxl_kms.c`.
- Integration role: top-level orchestration from PCI enumeration through hardware init, modeset init, DRM registration, and suspend/resume recovery.
- Risks/study notes: driver refuses revisions `< 4`; legacy VGA I/O ownership is only taken for older revisions; suspend waits for rings to drain and GC to finish, so stuck host/device state can stall PM paths.
