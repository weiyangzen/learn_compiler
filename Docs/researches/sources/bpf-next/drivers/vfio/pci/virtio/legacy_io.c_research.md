# Research: sources/bpf-next/drivers/vfio/pci/virtio/legacy_io.c

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/virtio/legacy_io.c`
- Purpose: emulates a legacy/transitional BAR0 and selected PCI config semantics for supported virtio-net VFs that expose admin-based legacy I/O instead of a real BAR0.
- Important symbols: `virtiovf_pci_bar0_rw()` dispatches BAR0 accesses; `virtiovf_pci_read_config()` and `virtiovf_pci_write_config()` patch config-space reads/writes; setup helpers `virtiovf_read_notify_info()`, `virtiovf_init_legacy_io()`, `virtiovf_open_legacy_io()`.
- Emulation details: BAR0 reads/writes are split between queue notify MMIO (`notify_addr`) and admin commands for common/device config regions; config reads force transitional IDs/revision/vendor/subsystem values and synthesize BAR0 as I/O space.
- Dependencies/integration: wraps generic VFIO PCI read/write/ioctl region-info entry points and uses `vfio_pci_core_ioread16/iowrite16()` plus `vfio_pci_core_range_intersect_range()` to patch only overlapping bytes.
- Feature gating: `virtiovf_support_legacy_io()` currently restricts support to virtio-net device ID `0x1041`, admin legacy I/O capability present, and no real BAR0.
- Risks/study notes: the emulated config shadow (`pci_cmd`, `pci_base_addr_0`) is partially maintained from guest writes, so reset handling (`virtiovf_legacy_io_reset_done()`) must clear it or guest-visible state drifts from device reality.
