# Research: sources/bpf-next/arch/csky/abiv2/strlen.S

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/strlen.S`
- Purpose: optimized ABI v2 `strlen`.
- Key symbols: alignment prologue, word-at-a-time scans using `tstnbz`, endian-specific byte-tail resolution.
- Dependencies/integration: exported from `strksyms.c`.
- Risks: fast path assumes `tstnbz` semantics correctly identify NUL-containing words.
- Study notes: returns byte count accumulated as it walks fixed-size chunks.
