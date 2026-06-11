# Research: sources/bpf-next/arch/arm64/kernel/pci.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/pci.c`
Purpose: trivial arm64 wrappers for raw PCI config-space reads/writes and NUMA bus-node lookup. Important symbols are `raw_pci_read()`, `raw_pci_write()`, and `pcibus_to_node()` under `CONFIG_NUMA`. Dependencies are only generic PCI core APIs like `pci_find_bus()` and bus ops. Integration role: provides arch hooks expected by generic PCI code. Risks are minimal; behavior is delegated entirely to discovered bus controllers. Study notes: there is no arm64-specific ECAM logic here.
