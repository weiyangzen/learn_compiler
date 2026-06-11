# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_pci_drv.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_pci_drv.c`
- Purpose: top-level PCI/DRM driver for AMD XDNA accelerators: PCI ID matching, DRM open/close, ioctl dispatch, probe/remove, runtime PM registration, firmware declarations.
- Key symbols/config: driver version `0.8`, `pci_ids`, `amdxdna_ids`, `amdxdna_drm_open()/close()`, ioctl table, `amdxdna_probe()/remove()`, and `amdxdna_drm_drv`.
- Dependencies/integration: wires per-device `amdxdna_dev_info` from `npu*_regs.c`, initializes IOMMU mode, sysfs, PM, GEM, context, and device-specific ops (`aie2_ops` here).
- Risks/study notes: open binds SVA unless forced-IOVA mode is enabled; remove destroys notifier workqueue before unplug/cleanup, so any late HMM work interactions are worth checking; ioctl locking largely centralizes on `xdna->dev_lock`.
