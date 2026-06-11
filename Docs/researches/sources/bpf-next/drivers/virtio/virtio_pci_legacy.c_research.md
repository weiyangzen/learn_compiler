# Research: sources/bpf-next/drivers/virtio/virtio_pci_legacy.c

Source group: `group-003509-8f1647ccdd94`
Grouped report: `Docs/researches/groups/group-003509-8f1647ccdd94_research.md`

## `sources/bpf-next/drivers/virtio/virtio_pci_legacy.c`
- Purpose: legacy virtio-pci transport backend implementing `virtio_config_ops` and queue lifecycle on top of low-level legacy register helpers.
- Important symbols/config:
  - Config ops: `vp_get_features`, `vp_finalize_features`, `vp_get/set`, `vp_get/set_status`, `vp_reset`.
  - Queue hooks: `setup_vq()`, `del_vq()`, `vp_config_vector()`.
  - `virtio_pci_legacy_probe()` fills backend callbacks into `struct virtio_pci_device` and marks `is_legacy = true`.
- Dependencies: low-level exported accessors from `virtio_pci_legacy_dev.c`, common queue/IRQ code in `virtio_pci_common.c`, legacy register layout macros from `linux/virtio_pci_legacy.h`.
- Integration role:
  - Converts generic virtio config access into bytewise IO port/MMIO accesses.
  - Restricts feature negotiation to 32 bits.
  - Creates vrings with `VIRTIO_PCI_VRING_ALIGN`, writes queue PFN, and optionally binds MSI-X vectors.
- Risks:
  - Legacy queue PFN is 32-bit; high-memory ring placement fails with `-E2BIG`.
  - `vp_finalize_features()` `BUG_ON`s if negotiated features exceed 32 bits.
  - Reset correctness depends on reading status/ISR to flush posted writes and pending interrupts.
- Study notes: read alongside `virtio_pci_legacy_dev.c`; this file is mostly policy/lifecycle while the companion file is pure register access.
