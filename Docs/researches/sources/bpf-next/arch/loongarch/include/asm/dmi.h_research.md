# Research: sources/bpf-next/arch/loongarch/include/asm/dmi.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/dmi.h`
LoongArch DMI remap/allocation helpers using direct-mapped cached addresses. `dmi_remap()` converts physical to cached virtual with `TO_CACHE`, `dmi_unmap()` is a no-op, and `dmi_alloc()` uses `memblock_alloc`. Integration is early firmware-table access; the study point is that remap here is not page-table-based.
