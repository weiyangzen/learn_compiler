# Research: sources/bpf-next/arch/csky/abiv1/Makefile

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/Makefile`
- Purpose: object list for ABI v1 support code.
- Key symbols: `alignment.o`, `bswapdi.o`, `bswapsi.o`, `cacheflush.o`, `mmap.o`.
- Dependencies/integration: gated by `CONFIG_CPU_NEED_SOFTALIGN` for `alignment.o`.
- Risks: object selection reflects ABI-v1-only hardware/software gaps.
- Study notes: small map of what v1 needs in C code versus assembly helpers.
