# Research: sources/bpf-next/drivers/vfio/pci/xe/main.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/pci/xe/main.c`
Purpose: VFIO PCI driver for Intel Xe virtual functions, adding live-migration state handling on top of `vfio_pci_core_device`. Important symbols are `xe_vfio_pci_core_device`, `xe_vfio_pci_migration_file`, `xe_vfio_set_state()`, and the `xe_sriov_vfio_*` hooks that suspend/resume/stream migration data through anon-inode files. Integration is through `vfio_device_ops`, `vfio_migration_ops`, PCI reset error handlers, and Intel PCI ID tables; migration is only enabled for SR-IOV VFs when `xe_sriov_vfio_migration_supported()` says so. Risks/study notes: reset and migration are tightly coupled through `state_mutex` and `reset_lock` to avoid lock inversion, and `xe_vfio_pci_reset_done()` appears worth auditing because the successful `mutex_trylock()` path can lead to `xe_vfio_pci_reset()` being reached twice.
