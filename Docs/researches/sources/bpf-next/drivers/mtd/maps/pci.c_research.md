# Research: sources/bpf-next/drivers/mtd/maps/pci.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/pci.c`
- Generic PCI-backed map driver with board-specific init/translate callbacks. Supported visible backends are Intel IQ80310 and Intel/DEC DC21285; `struct mtd_pci_info` supplies init/exit/address translation, and `mtd_pci_probe()` glues that into `do_map_probe()`.
- It depends on PCI BAR/ROM resources plus custom translation functions for odd board mappings. Risk/study note: the generic structure is clean, but `mtd_device_register()` is called without checking its return value, so registration failures would leak probed state.
