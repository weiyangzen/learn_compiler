# Research: sources/bpf-next/arch/sparc/kernel/pci_msi.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci_msi.c`
- Purpose: common sparc64 MSI layer that sits above controller-specific MSI queue operations and below generic PCI MSI plumbing.
- Important symbols: `sparc64_msiq_interrupt()` drains one MSI queue and dispatches `generic_handle_irq()` using `pbm->msi_irq_table`; `pick_msiq()` round-robins queues; `sparc64_setup_msi_irq()` allocates Linux IRQs, controller MSI numbers, and writes MSI messages; `sparc64_pbm_msi_init()` parses OF MSI properties and brings queues online.
- Dependencies/config: depends on `pci_impl.h`, OF properties like `#msi-eqs`, `msi-eq-size`, `msi-ranges`, `msi-address-ranges`, and controller `sparc64_msiq_ops`.
- Integration role: reused by FIRE and sun4v; after successful init it installs `pbm->setup_msi_irq` and `pbm->teardown_msi_irq` hooks for PCI core use.
- Risks: teardown linearly scans `msi_irq_table`; partial initialization falls back to “No MSI support” after freeing intermediates; queue IRQ request failure aborts all MSI enablement.
- Study notes: the queue cookie array binds queue IDs to interrupt handlers, while the bitmap tracks allocatable MSI numbers separately from Linux IRQ numbers.
