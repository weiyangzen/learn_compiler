# Research: sources/bpf-next/drivers/pci/irq.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/irq.c`
- Purpose: generic PCI IRQ helpers. It wraps threaded IRQ allocation/free (`pci_request_irq()`, `pci_free_irq()`), implements INTx swizzling and root-bridge pin resolution, assigns legacy IRQs through host-bridge callbacks, and provides atomic INTx mask/unmask checks.
- Important symbols/config: `pci_swizzle_interrupt_pin()` handles ARI vs slot-based swizzle; `pci_assign_irq()` relies on `pci_host_bridge.map_irq` / `swizzle_irq`; `pci_check_and_set_intx_mask()` reads command+status in one dword under `pci_lock`.
- Dependencies/integration/risk: sits between PCI enumeration and arch host-bridge IRQ mapping. Risks are legacy/arch-dependent behavior, assumptions about config layout (`BUILD_BUG_ON` guards), and the subtle “mask only if pending / unmask only if not pending” semantics.
