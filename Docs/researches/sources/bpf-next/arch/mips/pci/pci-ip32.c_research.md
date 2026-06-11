# Research: sources/bpf-next/arch/mips/pci/pci-ip32.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-ip32.c`
Purpose: SGI O2/MACE PCI host initialization plus bridge-error IRQ handling. Key symbols: `macepci_error()` decodes multiple hardware error bits, `mace_pci_controller`, and `mace_init()`. Dependencies: MACE register block globals, `mace_pci_ops`, IRQ APIs, and global `iomem_resource` / `ioport_resource`. Integration role: sets platform resource aperture, installs error IRQ, then registers the controller at `arch_initcall`. Risks/study notes: error handler only logs/clears conditions, so severe faults do not escalate; resource limits differ materially between 32-bit and 64-bit builds.
