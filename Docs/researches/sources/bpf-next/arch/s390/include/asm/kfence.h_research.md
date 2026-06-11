# Research: sources/bpf-next/arch/s390/include/asm/kfence.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/kfence.h`
Arch KFENCE pool setup: `arch_kfence_init_pool()` converts the pool to 4K mappings via `set_memory_4k()`, and `kfence_protect_page()` toggles mapping by calling `__kernel_map_pages()` on the backing `struct page`. `arch_kfence_test_address(addr)` masks to page base. Integration is with page-size conversion on s390; risk is that KFENCE assumes page-granular protection regardless of larger default mappings.
