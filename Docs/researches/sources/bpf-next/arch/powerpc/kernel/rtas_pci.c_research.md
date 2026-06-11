# Research: sources/bpf-next/arch/powerpc/kernel/rtas_pci.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/rtas_pci.c`
- Purpose: provides RTAS-backed PCI config-space access and PHB setup for PowerPC platforms that use firmware-mediated config transactions.
- Important symbols: `rtas_pci_dn_read_config()` / `_write_config()` perform the actual RTAS calls; `config_access_valid()` enforces standard vs extended config-space availability; `rtas_pci_ops` wires into generic PCI; `init_pci_config_tokens()` caches token lookups; `rtas_setup_phb()` assigns ops/buid and runs Python bridge workarounds.
- Dependencies: `struct pci_dn`, PHB `buid`, `rtas_call()`, EEH state checks, OF address parsing, and generic PCI bus ops.
- Integration role: this is the firmware-backed PCI transport beneath platform PHBs; other PCI layers see normal `pci_ops`.
- Risks: RTAS failures collapse to generic `PCIBIOS_DEVICE_NOT_FOUND`, which can hide firmware-specific causes; access beyond 256 bytes depends on `pci_ext_config_space`; Python workaround uses hardcoded MMIO offsets and model matching.
- Study notes: the `buid` split path distinguishes generic RTAS PCI config calls from IBM-specific ones; EEH-blocked config cycles are refused before RTAS is touched.
