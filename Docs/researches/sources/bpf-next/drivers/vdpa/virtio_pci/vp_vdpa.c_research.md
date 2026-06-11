# Research: sources/bpf-next/drivers/vdpa/virtio_pci/vp_vdpa.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vdpa/virtio_pci/vp_vdpa.c`
- Purpose: wraps a modern virtio-pci device as a vDPA device and management device, translating vDPA ops into virtio PCI common/notify/config capability accesses.
- Important symbols/config: `struct vp_vdpa`, `struct vp_vring`, `struct vp_vdpa_mgmtdev`; `vp_vdpa_ops` implements vDPA callbacks; `vp_vdpa_request_irq()` allocates MSI-X vectors lazily when `DRIVER_OK` is set; queue max is hardcoded as `VP_VDPA_QUEUE_MAX`.
- Dependencies/integration: depends on `virtio_pci_modern` helpers (`vp_modern_*`, `vp_ioread*`, `vp_iowrite*`), PCI IRQ vector management, and vDPA mgmt registration. `probe()` registers only a management device; actual vDPA device creation happens in `.dev_add`.
- Risks: live migration/state save is intentionally unsupported except trivial initial-state acceptance; IRQ allocation is deferred and tied to callback presence; queue notification address mapping failure aborts device creation.
- Study notes: key flow is `vp_vdpa_probe()` -> `vdpa_mgmtdev_register()` -> `vp_vdpa_dev_add()` -> `_vdpa_register_device()`. Compare `set_status/reset` with IRQ setup/teardown to understand lifecycle coupling.
