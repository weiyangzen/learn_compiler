# Research: sources/bpf-next/include/linux/cma.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/cma.h`
- Purpose: Contiguous Memory Allocator API.
- Important symbols/configuration: `struct cma` is opaque; exported queries expose base/size/name; reservation APIs declare or initialize CMA areas; allocation APIs (`cma_alloc`, `cma_release`, frozen variants) manage contiguous page ranges; constants describe minimum alignment and area naming.
- Dependencies: NUMA, init-time reservation, and page allocator concepts such as pageblocks.
- Integration role: subsystems needing large physically contiguous memory carve out named CMA regions and allocate/release from them later.
- Risks: CMA is tightly coupled to boot-time memory layout and migration behavior; reservation failures or wrong alignment/order parameters can break later allocations. The API mixes init-only and runtime functions.
- Study notes: `cma_declare_contiguous_nid()` is the central reservation primitive; frozen allocation variants suggest special handling for page state/migration paths.
