# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/pgalloc.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/pgalloc.h`
Purpose: arch wrapper selecting 32-bit vs 64-bit Book3S page-table allocation definitions. It also exposes `tlb_remove_table()` for deferred table freeing during TLB gather teardown.
Key symbols/config: `CONFIG_PPC64`, `tlb_remove_table()`, include switch to `asm/book3s/64/pgalloc.h` or `32/pgalloc.h`. Dependency is primarily `linux/mm.h`.
Integration/risk/study: This is a thin indirection layer; behavior lives in the included arch-specific headers. Study it together with the selected backend to understand page-table page lifecycle.
