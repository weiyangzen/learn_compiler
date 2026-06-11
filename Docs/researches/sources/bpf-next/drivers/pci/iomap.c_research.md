# Research: sources/bpf-next/drivers/pci/iomap.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/iomap.c`
- Purpose: default BAR mapping helpers. `pci_iomap_range()` / `_wc_range()` map BAR subranges as I/O-port cookies or MMIO; `pci_iomap()` / `_wc()` are convenience wrappers; optional `pci_iounmap()` preserves historical arch behavior.
- Important symbols/config: validation is via `pci_bar_index_is_valid()`, `pci_resource_start/len/flags`; WC mapping rejects I/O BARs.
- Dependencies/integration/risk: low-level PCI/MMIO helper used broadly by drivers. Main risk is intentional legacy behavior in `pci_iounmap()` for architectures with special ioport mappings; callers must not assume all mappings need `iounmap()`.
