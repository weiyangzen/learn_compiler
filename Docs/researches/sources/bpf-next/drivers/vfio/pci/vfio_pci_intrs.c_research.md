# Research: sources/bpf-next/drivers/vfio/pci/vfio_pci_intrs.c

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_intrs.c`
- Purpose: interrupt backend for VFIO PCI, covering INTx, MSI, MSI-X, ERR, and REQ eventfd registration and signaling.
- Important symbols: `struct vfio_pci_irq_ctx`; top-level dispatcher `vfio_pci_set_irqs_ioctl()`; INTx helpers `vfio_pci_intx_mask()`, `vfio_pci_intx_unmask()`; MSI helpers `vfio_msi_enable()`, `vfio_msi_set_vector_signal()`, `vfio_msi_disable()`.
- INTx model: supports physical masking through PCI 2.3 `DisINTx` or IRQ chip disable fallback; virtual INTx disable in config space feeds the same state; eventfd signaling is split from masking to avoid deadlock with eventfd wait queues.
- MSI/MSI-X model: vector allocation uses `pci_alloc_irq_vectors()` and dynamic MSI-X re-allocation when supported; each vector can bind/unbind its own eventfd and optionally reprogram cached MSI-X message state before `request_irq()`.
- Dependencies/integration: depends on `vdev->irq_type`, `virq_disabled`, `pci_2_3`, `nointx`, `ctx` xarray, and `memory_lock` helpers for safe MSI-X writes and BAR accessibility; core ioctl layer serializes most setup under `igate`.
- Risks/study notes: state transitions are easy to break because irq delivery mode is global per-device while eventfds are per-vector; MSI mask/unmask actions are not implemented, and INTx correctness relies on careful coordination between interrupt handler, config-space emulation, and virqfd threads.
