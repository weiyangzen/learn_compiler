# Research: sources/bpf-next/arch/csky/include/asm/bug.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/bug.h`
- Purpose: architecture BUG/trap declarations.
- Key symbols: `BUG()` emits `bkpt`; declarations for `die`, `do_trap`, `show_regs`, `show_code`.
- Dependencies/integration: plugs into generic `asm-generic/bug.h`.
- Risks: `BUG()` is immediate fatal trap with `unreachable()`, so it is both runtime and optimizer-significant.
- Study notes: small but central for fatal trap semantics.
