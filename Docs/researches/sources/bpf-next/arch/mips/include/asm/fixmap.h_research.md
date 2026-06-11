# Research: sources/bpf-next/arch/mips/include/asm/fixmap.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/fixmap.h`
- Purpose: compile-time fixed virtual mapping layout for color maps, kmap slots, and other boot/runtime special mappings.
- Important symbols/config: `enum fixed_addresses`, `FIXADDR_SIZE/START`, `fixrange_init()`, and `CONFIG_HIGHMEM`-dependent `FIX_KMAP_*`.
- Dependencies/integration/risk: depends on `page.h`, `spaces.h`, and highmem sizing. Integration is page-table setup and highmem temporary mappings. Risk is index sizing tied to `KM_MAX_IDX * NR_CPUS`.
