# Research: sources/bpf-next/arch/xtensa/mm/highmem.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/mm/highmem.c`
- Purpose: highmem kmap bookkeeping, especially cache-color-aware fixmap index selection.
- Key symbols/config: when aliasing exists, per-color `last_pkmap_nr_arr` and waitqueues are defined; `kmap_idx()` folds CPU-local kmap slot and color into a `fixed_addresses` index. `kmap_init()` sanity-checks layout and initializes waitqueues.
- Dependencies/integration: depends on fixmap/highmem infrastructure and Xtensa dcache color macros.
- Risks/study notes: color reversal is intentional because fixmap grows downward. Small file, but it encodes the key design choice that highmem mappings are color-aware.
