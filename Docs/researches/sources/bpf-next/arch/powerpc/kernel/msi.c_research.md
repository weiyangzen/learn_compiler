# Research: sources/bpf-next/arch/powerpc/kernel/msi.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/msi.c`
- Purpose: thin arch wrapper around platform MSI setup/teardown callbacks for PCI devices.
- Important symbols/config: `arch_setup_msi_irqs()`, `arch_teardown_msi_irqs()`. Notable rule: plain MSI (`PCI_CAP_ID_MSI`) rejects `nvec > 1` on PowerPC.
- Dependencies: `pci_bus_to_host()` for host bridge lookup, `struct pci_controller.controller_ops.setup_msi_irqs` / `teardown_msi_irqs`.
- Integration role: bridges generic PCI MSI enable/disable flows to PHB-specific firmware/platform implementations.
- Risks: returns `-ENOSYS` when callbacks are absent but teardown may still be called later; multi-vector MSI support is explicitly incomplete.
- Study notes: behavior is intentionally minimal; the real platform logic lives behind `controller_ops`.
