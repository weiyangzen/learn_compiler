# Research: sources/bpf-next/arch/csky/include/asm/io.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/io.h`
- Purpose: ordered MMIO access primitives and `ioremap_wc`.
- Key symbols: `readb/readw/readl` with `rmb()`, `writeb/writew/writel` with `wmb()` and optional trailing `mb()`, `ioremap_wc`.
- Dependencies/integration: depends on cache-generation config and page attribute bits.
- Risks: write ordering differs between CACHEV1 and CACHEV2; comments explain fast-retire hazard.
- Study notes: this file captures a key hardware difference in MMIO semantics.
