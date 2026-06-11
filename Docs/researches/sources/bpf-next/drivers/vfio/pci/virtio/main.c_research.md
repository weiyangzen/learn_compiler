# Research: sources/bpf-next/drivers/vfio/pci/virtio/main.c

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/virtio/main.c`
- Purpose: module entry point for the virtio-specific VFIO PCI driver, selecting the right `vfio_device_ops` variant per device capabilities.
- Important symbols: three ops tables `virtiovf_vfio_pci_ops`, `virtiovf_vfio_pci_lm_ops`, `virtiovf_vfio_pci_tran_lm_ops`; probe/remove pair `virtiovf_pci_probe()` / `virtiovf_pci_remove()`; AER reset callback `virtiovf_pci_aer_reset_done()`.
- Probe logic: only VFs are eligible for specialized modes; legacy-I/O support picks transitional LM ops, migration-only support picks LM ops, otherwise generic VFIO PCI ops are used; `virtiovf_set_migratable()` is called when device parts admin support exists.
- Lifecycle integration: open path always enters generic core enable, may open legacy I/O state, opens migration state, then finishes generic enable; close path either adds migration cleanup or uses generic close directly depending on selected ops table.
- Dependencies: VFIO PCI core, virtio PCI admin helpers, legacy I/O module, migration module.
- Risks/study notes: behavioral differences come from ops-table selection rather than scattered conditionals, so understanding which ops table probe selects is essential before tracing any runtime path.
