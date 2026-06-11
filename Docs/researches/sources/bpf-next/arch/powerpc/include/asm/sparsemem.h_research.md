# Research: sources/bpf-next/arch/powerpc/include/asm/sparsemem.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/sparsemem.h`
- Sparse memory and memory-hotplug declarations for PPC.
- It fixes `SECTION_SIZE_BITS` at 24 when `CONFIG_SPARSEMEM` is enabled, and under hotplug declares `remove_section_mapping()`, `memory_add_physaddr_to_nid()`, and NUMA-aware `hot_add_scn_to_nid()` with a stub fallback.
- Integration role is arch support for memory model sizing and node assignment during hot-add/remove.
- Study note: section size is architecture policy here; hotplug callers rely on these hooks for page table and NUMA bookkeeping.
