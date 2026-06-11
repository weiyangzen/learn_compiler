# Research: sources/bpf-next/arch/um/include/shared/um_malloc.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/um_malloc.h`
- Purpose: UML memory-allocation wrapper declarations.
- Important symbols: `uml_kmalloc()`, `kfree()`, `vmalloc_noprof()`/`vmalloc`, `vfree()`.
- Dependencies/integration: lets user-side code allocate through kernel allocators once available.
- Risks/study notes: actual `uml_kmalloc()` is implemented in `kernel/mem.c` as a direct `kmalloc()` wrapper.
