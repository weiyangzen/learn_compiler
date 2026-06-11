# Research: sources/bpf-next/include/media/frame_vector.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/frame_vector.h`
Purpose: typed wrapper around a flexible array of pinned frames used by `frame_vector.c`, abstracting whether entries are `struct page *` or PFNs. Key API is `get_vaddr_frames()` / `put_vaddr_frames()` plus lazy converters `frame_vector_pages()` and `frame_vector_pfns()`, with `got_ref` and `is_pfns` tracking ownership/representation.  
Dependencies/integration: relies on core MM types like `struct page` and kernel error-pointer conventions (`ERR_PTR`). Risk/study note: callers must respect the representation switch and handle `ERR_PTR()` from `frame_vector_pages()`; `void *ptrs[]` makes type safety entirely API-driven.
