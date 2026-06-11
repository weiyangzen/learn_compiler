# Research: sources/bpf-next/include/linux/bootmem_info.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bootmem_info.h`
- Purpose: tracks bootmem-origin metadata encoded in `page->private`, mainly for memory hotplug and freeing boot-time allocations into the buddy allocator.
- Important symbols:
  - `enum bootmem_type` defines encoded low-bit tags such as `SECTION_INFO`, `MIX_SECTION_INFO`, `NODE_INFO`.
  - Under `CONFIG_HAVE_BOOTMEM_INFO_NODE`, exported helpers register node/memmap ownership and manipulate per-page bootmem refs.
  - `bootmem_type()` and `bootmem_info()` decode `page->private` into type and payload.
  - `free_bootmem_page()` has two implementations: metadata-aware under the config option, simple `free_reserved_page()` fallback otherwise.
- Configuration/state:
  - Feature-gated behavior changes substantially with `CONFIG_HAVE_BOOTMEM_INFO_NODE`.
  - Encoding convention: low 4 bits of `page->private` are type, high bits are info payload.
- Dependencies: `linux/mm.h`, `linux/kmemleak.h`, `struct page`, PFN helpers, page refcounting, and VM bug checks.
- Integration role: provides a narrow interface for code that needs to release memblock-allocated pages later while preserving hotplug-specific metadata.
- Risks:
  - Reuses `page->private`; any conflicting page-private consumer would be fatal.
  - `free_bootmem_page()` asserts `page_ref_count(page) == 2` and only accepts section-info types in the hotplug-aware path.
  - Fallback path silently treats everything as reserved-page freeing plus kmemleak notification.
- Study notes: this header is mostly about encoding and conditional semantics; the actual producers of `page->private` state are outside the prompt.
