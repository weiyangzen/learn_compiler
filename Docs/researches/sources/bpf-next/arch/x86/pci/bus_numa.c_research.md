# Research: sources/bpf-next/arch/x86/pci/bus_numa.c

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/pci/bus_numa.c`
- Purpose: shared storage and helpers for x86 PCI root-bus NUMA/resource information discovered by native host-bridge code.
- Important symbols/configuration: global `LIST_HEAD(pci_root_infos)`; `alloc_pci_root_info()` allocates/links root-bus records; `x86_pci_root_bus_node()` and `x86_pci_root_bus_resources()` expose node/resources to the rest of arch PCI code; `update_res()` merges or appends resource windows.
- Dependencies: generic kernel lists/resources and the local `bus_numa.h` types.
- Integration role: glue layer between early platform-specific probing (`amd_bus.c`, `broadcom_bus.c`) and generic root-bus scanning in `common.c` / `acpi.c`.
- Risks: resource merging is simple interval coalescing by matching flags only; no deeper validation is done. If no info exists, callers silently fall back to default global `ioport_resource`/`iomem_resource`.
- Study notes: this is the minimal shared state model for native root-bus knowledge on x86.
