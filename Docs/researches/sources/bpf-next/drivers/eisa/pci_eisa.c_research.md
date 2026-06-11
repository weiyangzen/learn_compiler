# Research: sources/bpf-next/drivers/eisa/pci_eisa.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/eisa/pci_eisa.c`
- Purpose: minimal early-init bridge driver that turns any PCI class `PCI_CLASS_BRIDGE_EISA` device into an `eisa_root_device`.
- Important symbols: `pci_eisa_root` singleton, `pci_eisa_init()`, and `pci_eisa_init_early()` registered with `subsys_initcall_sync`.
- Integration/deps: walks PCI devices, enables the bridge, reuses the first I/O resource from the parent PCI bus as the EISA aperture, then calls `eisa_root_register()`.
- Risks/study notes: only one static `pci_eisa_root` exists, so multiple bridges would overwrite shared state. Errors use `-1` in some paths instead of a specific errno. The early init ordering comment is important: EISA must register before PnP resource consumers claim the bus.
