# Research: sources/bpf-next/tools/testing/memblock/internal.h

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/memblock/internal.h`
Purpose: userspace shim layer for memblock internals expected by kernel `memblock.c`. Important items include `memblock_debug`, `pr_warn_ratelimited`, dummy `struct page`, stubbed helpers like `page_address()`, `virt_to_page()`, `memblock_free_pages()`, `accept_memory()`, `deferred_pages_enabled()`, `kasan_reset_tag()`, and `__SetPageReserved`.

Dependencies are kernel types/macros brought in elsewhere. Integration role is critical ABI scaffolding that lets the kernel allocator code compile in userspace while neutering irrelevant VM behaviors. Risks/study notes: this file defines global `mirrored_kernelcore = false` in a header, duplicates `for_each_valid_pfn`, and uses `BUG()` in stubs, so ODR/build hygiene and accidental call paths matter.
