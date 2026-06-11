# Research: sources/bpf-next/arch/mips/pci/pci-generic.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-generic.c`
Purpose: generic MIPS PCI BIOS helpers for modern/generic host bridges. Key symbols: `pcibios_align_resource()` with ISA/VGA alias avoidance, `pcibios_fixup_bus()`, and optional `pci_remap_iospace()`. Dependencies: generic Linux PCI host-bridge APIs such as `pci_find_host_bridge()`, `pci_align_resource()`, and `ioremap()`. Integration role: shared fallback when platforms use generic PCI driver model instead of legacy `pci_controller`. Risks/study notes: alignment policy is intentionally conservative for broken 10-bit I/O decoders; `pci_remap_iospace()` warns and fails unless the I/O resource starts at zero.
