# Research: sources/bpf-next/arch/x86/mm/amdtopology.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/mm/amdtopology.c`
Purpose: early AMD NUMA discovery by reading northbridge PCI config space directly. Important symbols: `find_northbridge()`, `amd_numa_init()`, `nodeids[8]`, and use of node memory base/limit registers at offsets `0x40+`/`0x44+`. Dependencies/integration: requires `early_pci_allowed()`, populates `numa_nodes_parsed` and memblks via `numa_add_memblk()`, then maps APIC IDs to nodes using `topology_get_domain_size()`. Risks: hardware decoding is old and hard-coded to specific AMD device IDs and register layouts; invalid interleaving/sortedness checks fail init early, so this is platform-specific bootstrap logic.
