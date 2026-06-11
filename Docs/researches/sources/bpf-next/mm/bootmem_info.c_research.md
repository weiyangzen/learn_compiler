# Research: sources/bpf-next/mm/bootmem_info.c

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/mm/bootmem_info.c`
- Purpose: track boot-time metadata pages so reserved bootmem structures can later be released correctly, especially for memory hotplug-aware systems.
- Important symbols: `get_page_bootmem()` encodes bootmem owner info/type into `page->private` and bumps refcount; `put_page_bootmem()` validates bootmem type and frees the reserved page when the refcount drops to one; `register_page_bootmem_info_section()` tags `mem_section_usage` backing pages; `register_page_bootmem_info_node()` tags `pglist_data` pages and per-section metadata for a node.
- Dependencies: memblock/memory-hotplug internals, `mem_section`/SPARSEMEM helpers, `kmemleak_free_part_phys()`, and page-private encoding via `bootmem_type(page)`.
- Integration role: support code for systems that keep bootmem metadata alive after boot and need to account/release it safely when memory topology changes.
- Risks: correctness depends on tight encoding constraints in `page->private` (`type` in low 4 bits, `info` shifted above that). The code uses `BUG_ON()` for invalid type/range assumptions, so misuse is fatal.
- Study notes: the main thing to understand is that bootmem metadata pages are represented as reserved pages with extra typed ownership, not ordinary alloc/free objects.
