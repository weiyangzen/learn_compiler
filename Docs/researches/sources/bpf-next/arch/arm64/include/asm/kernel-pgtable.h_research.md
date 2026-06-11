# Research: sources/bpf-next/arch/arm64/include/asm/kernel-pgtable.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kernel-pgtable.h`
- Purpose: sizes the early arm64 kernel and idmap page-table allocations before the full MM subsystem exists, especially for the swapper page tables and identity map used during boot/relocation.
- Key symbols/config: `SWAPPER_BLOCK_SHIFT`, `SWAPPER_SKIP_LEVEL`, `SWAPPER_PGTABLE_LEVELS`, `IDMAP_LEVELS`, `EARLY_PAGES()`, `INIT_DIR_SIZE`, `INIT_IDMAP_DIR_SIZE`; behavior pivots on `PMD_SIZE`, `MIN_KIMG_ALIGN`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_RELOCATABLE`, and `SEGMENT_ALIGN`.
- Integration/risk/study: depends on `boot.h`, `pgtable-hwdef.h`, `sparsemem.h`, and address constants like `KIMAGE_VADDR`; the macros encode boot-time alignment assumptions, so page-size changes, relocatable kernels, or segment layout changes can silently alter required bootstrap memory.
