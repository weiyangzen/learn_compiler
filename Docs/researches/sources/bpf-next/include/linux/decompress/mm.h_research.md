# Research: sources/bpf-next/include/linux/decompress/mm.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/decompress/mm.h`
- Purpose: memory-allocation shim layer for decompressor code, with separate preboot (`STATIC`) and normal kernel modes.
- Important symbols/config: preboot globals `malloc_ptr`, `malloc_count`, trivial `malloc/free`, aliases `large_malloc/large_free`, and `INIT`/`STATIC` macros; non-STATIC mode maps to `kmalloc/kfree/vmalloc/vfree`.
- Dependencies/integration: preboot mode depends on external `free_mem_ptr` / `free_mem_end_ptr` symbols and relocation constraints; standalone mode depends on slab/vmalloc/init headers.
- Risks/study notes: preboot allocator is intentionally simplistic: no per-allocation metadata, LIFO-free not enforced, and all memory resets only when `malloc_count` returns to zero. Architectures can null out `STATIC_RW_DATA`, so code must tolerate these globals being defined in unusual linkage contexts.
