# Research: sources/bpf-next/drivers/vfio/pci/virtio/common.h

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/virtio/common.h`
- Purpose: shared internal definitions for the virtio-specific VFIO PCI driver.
- Important symbols: migration file/buffer state machines via `enum virtiovf_migf_state`, `enum virtiovf_load_state`; stream record header `struct virtiovf_migration_header`; device wrapper `struct virtiovf_pci_core_device` embedding `struct vfio_pci_core_device`.
- Legacy I/O state: under `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY`, stores virtual BAR0 buffer, mutex, notify BAR info, and cached virtual PCI config fields (`pci_base_addr_0`, `pci_cmd`).
- Migration state: flags `migrate_cap`, `deferred_reset`; locks `state_mutex`, `reset_lock`; active save/restore files `resuming_migf` and `saving_migf`.
- Integration role: defines the interfaces exported between `main.c`, `legacy_io.c`, and `migrate.c`.
- Risks/study notes: the migration path relies on several layered states at once: VFIO migration state, per-file load/save state, and deferred reset handling.
