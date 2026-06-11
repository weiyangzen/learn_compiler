# Research: sources/bpf-next/drivers/char/agp/alpha-agp.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/agp/alpha-agp.c`
- Purpose: Alpha architecture AGP backend integration using Alpha machine-vector AGP ops rather than PCI chipset-specific logic.
- Important symbols: page-fault handler `alpha_core_agp_vm_fault()`, `alpha_core_agp_driver`, setup `alpha_core_agp_setup()`, fake `pci_dev` creation, global `alpha_bridge`.
- Dependencies: Alpha-specific `alpha_agp_info`, machine vector callbacks, AGP backend core, VM fault ops.
- Integration role: wraps platform AGP hooks into the generic AGP bridge model so the shared backend can manage memory/aperture state.
- Risks: builds a fake `pci_dev`; translation faults return `SIGBUS`; assumes Alpha platform AGP ops are present and correctly initialized.
- Study notes: unlike PCI-chipset drivers, this file is mostly an adapter from architecture hooks to `struct agp_bridge_driver`.
