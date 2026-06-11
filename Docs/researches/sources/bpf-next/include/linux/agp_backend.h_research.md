# Research: sources/bpf-next/include/linux/agp_backend.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/agp_backend.h`
- Purpose: backend-facing AGP kernel interface for bridges and AGP memory objects.
- Important symbols/configuration: `struct agp_kern_info` summarizes aperture and bridge capabilities; `struct agp_memory` holds pages, key, type, aperture bind state, mapped list, and DMA scatterlist; exported operations allocate/free/bind/unbind memory, enable bridges, and acquire/release backend ownership.
- Dependencies/integration: depends on PCI, VM ops, pages/scatterlists, and a global `agp_bridge` / `agp_bridges` registry.
- Risks: structures expose mutable linkage fields (`next`/`prev`) intended for caller-side list management while the rest is backend-owned; legacy API shape implies stateful global ownership.
- Study notes: AGP is old infrastructure, and the comments clearly separate what callers may mutate from backend-maintained fields.
