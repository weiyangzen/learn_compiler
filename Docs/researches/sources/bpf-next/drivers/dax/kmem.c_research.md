# Research: sources/bpf-next/drivers/dax/kmem.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/kmem.c`
- Backend that converts devdax ranges into hotplugged System RAM.
- Important symbols: `dev_dax_kmem_probe()`, `dax_kmem_range()`, `struct dax_kmem_data`, memory-tier integration via `mt_find_alloc_memory_type()`, and hotremove path `dev_dax_kmem_remove()`.
- Dependencies / integration: binds to `DAXDRV_KMEM_TYPE` devices, reserves range-aligned subranges, registers memory groups, and calls `add_memory_driver_managed()` to online DAX-backed memory as RAM.
- Risks / study notes: alignment truncation is expected and warned; some bytes may be lost. Hotremove failure is persistent for the boot and leaks reserved memory intentionally. NUMA node validity is mandatory; incorrect target-node metadata breaks kmem admission.
