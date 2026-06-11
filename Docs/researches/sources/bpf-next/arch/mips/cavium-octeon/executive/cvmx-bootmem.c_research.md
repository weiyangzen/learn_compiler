# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-bootmem.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-bootmem.c`
- Purpose: boot-time physical memory allocator and named-block registry derived from the Octeon SDK.
- Important symbols: `cvmx_bootmem_desc` global descriptor; raw field access helpers for potentially remotely-addressed descriptors; `cvmx_bootmem_phy_alloc()` first-fit allocator over a linked free list; `__cvmx_bootmem_phy_free()` coalescing free; named-block helpers `cvmx_bootmem_phy_named_block_find/alloc/free`; `cvmx_bootmem_alloc_named_range_once()` implements one-time named initialization.
- Dependencies/integration: depends on Octeon physical memory access helpers, spinlocks, and descriptor ABI from `cvmx-bootmem.h`; serves as backing allocator for command queues, boot vectors, and other executive structures.
- Risks: shared-structure version checks are limited to major version 3; free-list manipulation is manual and easy to corrupt; some APIs bypass locking with flags, so call discipline matters.
- Study notes: Linux 64-bit path maps descriptors through `cvmx_phys_to_ptr`; many comments discuss ABI/runtime combinations explicitly.
