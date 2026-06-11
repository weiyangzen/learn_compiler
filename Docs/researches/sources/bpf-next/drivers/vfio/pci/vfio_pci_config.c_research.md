# Research: sources/bpf-next/drivers/vfio/pci/vfio_pci_config.c

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_config.c`
- Purpose: virtualizes PCI config space for VFIO PCI devices by splitting access into per-capability permission models, mixing hardware passthrough with emulated `vconfig` state.
- Important symbols: `struct perm_bits` is the core policy object (`virt`, `write`, `readfn`, `writefn`); shared tables `cap_perms[]`, `ecap_perms[]`, `unassigned_perms`, `virt_perms`; init/teardown via `vfio_pci_init_perm_bits()` and `vfio_pci_uninit_perm_bits()`.
- Core flow: `vfio_config_init()` allocates `pci_config_map` and `vconfig`, snapshots the standard header, discovers standard/ext capabilities with `vfio_cap_init()` / `vfio_ecap_init()`, then `vfio_pci_config_rw[_single]()` dispatches each aligned access chunk to the right permission handler.
- Virtualization hotspots: BARs are always virtualized and lazily fixed up by `vfio_bar_fixup()`; `PCI_COMMAND` handling in `vfio_basic_config_write()` coordinates `memory_lock`, BAR restore after backdoor reset, dma-buf revoke/restore, and INTx disable emulation; PM, VPD, MSI, PCIe FLR, AF FLR each have capability-specific write handlers.
- Dependencies/integration: tightly coupled to `vfio_pci_core_device` fields (`vconfig`, `pci_config_map`, `rbar`, `msi_perm`, `memory_lock`, `bardirty`, `virq_disabled`, `irq_type`) plus helpers from core/intrs/dmabuf (`vfio_pci_zap_and_down_write_memory_lock()`, `vfio_pci_dma_buf_move()`, `vfio_pci_intx_mask()`).
- Risks/study notes: many behaviors depend on exact PCI capability layout and partial-read/write alignment; hidden/unknown capabilities are intentionally exposed as raw or synthetic regions; reset/power transitions can silently invalidate hardware state, so BAR restore and PM save/restore paths are critical to correctness.
