# Research: sources/bpf-next/arch/x86/pci/bus_numa.h

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/pci/bus_numa.h`
- Purpose: declarations for the native root-bus resource/NUMA data structures used by x86 PCI probing helpers.
- Important symbols/configuration: `struct pci_root_res`, `struct pci_root_info`, exported `pci_root_infos`, `alloc_pci_root_info()`, and `update_res()`.
- Dependencies: expects standard kernel list/resource types from includers.
- Integration role: private header tying together `amd_bus.c`, `broadcom_bus.c`, and `bus_numa.c`.
- Risks: comments note transparent sub-bus entries consume extra slots, but the structure itself does not enforce limits; correctness depends on callers building sane lists.
- Study notes: read this before the two platform-specific bus files; it defines the exact shape of the shared cache.
