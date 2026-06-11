# Research: sources/bpf-next/arch/loongarch/include/asm/fixmap.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/fixmap.h`
Compile-time fixed mapping layout for this architecture. It defines the `fixed_addresses` enum, optional highmem kmap window, early console slot, range calculations, `FIXMAP_PAGE_IO`, and `fixrange_init()`. Integration is early MM setup and highmem support; the main study point is how `FIXADDR_TOP` from generic MM interacts with these arch slots.
