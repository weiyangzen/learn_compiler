# Research: sources/bpf-next/drivers/iommu/iommu.c

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommu.c`
- Purpose: main IOMMU core implementation for device discovery, group lifecycle, default-domain policy, attach/detach, map/unmap, PASID handling, reserved regions, DMA ownership arbitration, and reset coordination.
- Key symbols: `struct iommu_group`, `struct group_device`, global `iommu_device_list`, `iommu_buses[]`, init paths `iommu_subsys_init()`/`iommu_init()`, probe paths `iommu_probe_device()`/`bus_iommu_probe()`, group APIs, mapping APIs, PASID APIs, and PCI reset helpers.
- Configuration/policy: boot params `iommu.passthrough` and `iommu.strict` feed `iommu_def_domain_type`, `iommu_dma_strict`, and `iommu_cmd_line`; default-domain selection also reacts to Kconfig such as `CONFIG_IOMMU_DMA`, `CONFIG_IOMMU_DEFAULT_PASSTHROUGH`, and platform memory-encryption state.
- Dependencies: bus notifiers, PCI ACS/ATS/PASID support, DMA-IOMMU helpers, tracepoints, debugfs/debug hooks, xarray/IDA/kobject infrastructure, and optional `iommufd`/MSI integrations.
- Integration role: this is the glue between low-level `iommu_ops` drivers and higher layers such as generic DMA API users, VFIO/iommufd, sysfs, and firmware-described device discovery.
- Risks: locking and lifetime rules are dense (`iommu_probe_device_lock`, `group->mutex`, `iommu_device_lock`, `pasid_array`), and several paths intentionally tolerate partial failure with rollback or “must succeed” semantics to avoid UAF.
- Visible sharp edges: the file contains an explicit `FIXME` around `probe_finalize()` lock ordering, and `iommu_map_nosync()` appears to invert success/error handling after `__iommu_map_domain_pgtbl()` because successful non-PT maps return before trace/debug hooks while error paths fall through and return `0`; that control flow is worth verifying during study.
