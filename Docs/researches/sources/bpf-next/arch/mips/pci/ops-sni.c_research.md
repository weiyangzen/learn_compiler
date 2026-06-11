# Research: sources/bpf-next/arch/mips/pci/ops-sni.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/ops-sni.c`
- Purpose: Two SNI PCI config backends: `pcimt` ASIC-specific and `pcit` legacy x86-style CF8/CFC.
- Key symbols/config: `set_config_address()`/`pcit_set_config_address()` validate ranges and issue type-1 style accesses. `pcit_read()` probes for bus-0 device presence via a write-then-status check to avoid data bus errors.
- Dependencies/integration: depends on SNI MMIO/IO-port addresses from `<asm/sni.h>`.
- Risks/study notes: this file contains two distinct hardware paths; choosing the wrong `pci_ops` for a board would fail badly. Presence probing in `pcit_read()` is nonstandard but necessary.
