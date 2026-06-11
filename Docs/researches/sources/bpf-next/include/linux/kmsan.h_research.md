# Research: sources/bpf-next/include/linux/kmsan.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kmsan.h`
- Purpose: main subsystem-facing KMSAN API spanning task lifecycle, page/slab/vmalloc/ioremap integration, DMA/USB handling, metadata access, and runtime enable/disable controls.
- Important symbols/config: `CONFIG_KMSAN` gates full behavior. Notable globals are `kmsan_enabled` and `panic_on_kmsan`; `KMSAN_WARN_ON` can disable KMSAN and optionally `BUG()` on internal consistency failures. `memset_no_sanitize_memory()` provides an explicitly uninstrumented memset path.
- Integration role: MM, allocator, mapping, DMA, and entry code all hook here so KMSAN can maintain shadow/origin state across major kernel memory flows.
- Risks/study notes: several helpers return status that callers must check (`kmsan_memblock_free_pages()`, `kmsan_vmap_pages_range_noflush()`, `kmsan_ioremap_page_range()`). The API surface is broad and cross-cutting, so partial integration would create false positives or false negatives. The “runtime” caveat around `kmsan_unpoison_entry_regs()` is especially specific.
