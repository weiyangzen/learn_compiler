# Research: sources/bpf-next/arch/powerpc/kernel/pci-common.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/pci-common.c`
- Purpose: shared PowerPC PCI host-bridge, resource, IRQ, legacy I/O, and bus-scanning support used by both 32-bit and 64-bit variants.
- Important symbols/config: controller lifecycle (`pcibios_alloc_controller()`, `pcibios_free_controller()`), PHB numbering (`get_phb_number()`), IRQ mapping (`pci_read_irq_line()` and notifier-managed `pci_intx_virq` refs), resource survey/allocation (`pcibios_resource_survey()` and helpers), PHB scan entry `pcibios_scan_phb()`.
- Dependencies: `struct pci_controller`, OF/device-tree helpers, `ppc_md` machine hooks, PCI core fixup infrastructure, irqdomain/MSI subsystems, hotplug/resource APIs.
- Integration role: central glue between generic Linux PCI enumeration/resource assignment and PowerPC-specific PHB topology, firmware data, legacy mapping rules, and DMA/IRQ quirks.
- Risks: many global mutable lists/bitmaps (`hose_list`, `phb_bitmap`, INTx tracking) require locking discipline; resource handling intentionally mutates broken firmware assignments; several behaviors depend on PCI flags like `PCI_PROBE_ONLY` / `PCI_REASSIGN_ALL_RSRC`.
- Study notes: the big conceptual areas are PHB discovery/numbering, OF `ranges` translation into resources, IRQ mapping lifetime, and the two-pass resource claim/reassign flow.
