# Research: sources/bpf-next/arch/mips/pci/pci-sb1250.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-sb1250.c`
Purpose: Broadcom SB1250 PCI glue for firmware-initialized systems and optional LDT bridge. Key symbols: config-space mapping via `cfg_space`, access guards `sb1250_pci_can_access()`, `sb1250_pcibios_read/write`, controller/resources, and `sb1250_pcibios_init()`. Dependencies: Sibyte system config registers, optional LDT support, and firmware expectation via `PCI_PROBE_ONLY`. Integration role: detects host vs device mode, maps config/I/O windows with endianness policy, possibly maps LDT EOI region, then registers controller. Risks/study notes: file explicitly relies on firmware to assign resources; config access to hidden/disallowed devices returns all-ones to simulate master aborts.
