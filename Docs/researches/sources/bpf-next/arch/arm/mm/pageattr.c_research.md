# Research: sources/bpf-next/arch/arm/mm/pageattr.c

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/pageattr.c`
- Purpose: Runtime kernel page-attribute changes for ARM mappings in module/vmalloc space.
- Key symbols/config: `change_page_range()`, `__change_memory_common()`, `change_memory_common()`, exported APIs `set_memory_ro/rw/nx/x/valid`. Uses `L_PTE_RDONLY`, `L_PTE_XN`, `L_PTE_VALID`.
- Dependencies/integration: Walks `init_mm` with `apply_to_page_range()`, updates PTEs with `set_pte_ext()`, then flushes TLBs via `flush_tlb_kernel_range()`.
- Risks/study notes: Only supports PAGE_SIZE mappings and explicitly rejects addresses outside `MODULES_VADDR..MODULES_END` and `VMALLOC_START..VMALLOC_END`. `set_memory_valid()` bypasses the range guard and operates directly on the passed address span.
