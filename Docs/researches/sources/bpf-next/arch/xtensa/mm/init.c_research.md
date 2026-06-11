# Research: sources/bpf-next/arch/xtensa/mm/init.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/mm/init.c`
- Purpose: boot-time memory discovery/accounting, memmap command-line parsing, VM layout printing, and `protection_map` definition.
- Key symbols/config: `bootmem_init()` reserves low memory/zero page, scans FDT reserved memory, sets `min_low_pfn/max_pfn/max_low_pfn`, runs `early_memtest()`, and sets DMA contiguous limits. `parse_memmap_opt()` handles `memmap=` syntaxes `size@start`, `size$start`, and bare reserve-at-top. `protection_map[]` defines Xtensa VM permission-to-PTE mapping.
- Dependencies/integration: memblock, DMA reservation, zones setup, DT reserved-memory scan, and generic VM macros.
- Risks/study notes: `memmap` parsing here changes memblock state directly, so command-line mistakes can radically alter boot memory. `print_vm_layout()` is useful orientation because many other files assume these address-region relationships.
