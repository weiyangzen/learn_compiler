# Research: sources/bpf-next/drivers/media/common/videobuf2/frame_vector.c

Source group: `group-002103-99d525b1c7d6`
Grouped report: `Docs/researches/groups/group-002103-99d525b1c7d6_research.md`

## `sources/bpf-next/drivers/media/common/videobuf2/frame_vector.c`
- Purpose: utility for pinning user virtual address ranges and carrying the resulting backing frames as either `struct page *` pointers or PFNs inside `struct frame_vector`.
- Important symbols/config: `get_vaddr_frames()` pins with `pin_user_pages_fast(..., FOLL_LONGTERM | [FOLL_WRITE])`; `put_vaddr_frames()` unpins via `unpin_user_pages()`. `frame_vector_to_pages()` and `frame_vector_to_pfns()` convert in-place between representations. `frame_vector_create()` allocates with `kvmalloc(struct_size(...))`; `frame_vector_destroy()` asserts no outstanding frames.
- Dependencies: uses MM/pinning APIs from `<linux/mm.h>` and related headers, plus `struct frame_vector` helpers from `<media/frame_vector.h>` such as `frame_vector_pages()` and `frame_vector_pfns()`.
- Integration role: provides common videobuf2 infrastructure for importing user-backed memory safely enough for long-term media buffer use, while allowing downstream code to work with either pages or PFNs.
- Risks: long-term page pinning (`FOLL_LONGTERM`) has system-wide MM implications and must be paired with `put_vaddr_frames()`. Conversion APIs do not acquire new page refs; callers must respect whether refs were actually taken (`got_ref`). The file comment mentions it no longer follows `VM_IO` mappings, so users expecting arbitrary PFN-mapped VMAs may get failures.
- Study notes: the representation is intentionally mutable but not type-safe; `vec->ptrs` is reinterpreted as either `struct page **` or `unsigned long *`. Track `is_pfns`, `got_ref`, and `nr_frames` carefully when reading callers.
