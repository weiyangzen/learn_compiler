# Research: sources/bpf-next/arch/csky/abiv1/bswapdi.c

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/bswapdi.c`
- Purpose: exports 64-bit byte-swap libgcc-style helper for ABI v1.
- Key symbols: `__bswapdi2`, `EXPORT_SYMBOL`.
- Dependencies/integration: uses `___constant_swab64`.
- Risks: none; trivial wrapper.
- Study notes: exists because toolchain/runtime may expect this symbol.
