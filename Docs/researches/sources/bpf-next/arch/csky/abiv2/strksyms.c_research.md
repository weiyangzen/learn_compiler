# Research: sources/bpf-next/arch/csky/abiv2/strksyms.c

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/strksyms.c`
- Purpose: exports ABI v2 string/memory symbols.
- Key symbols: `EXPORT_SYMBOL(memcpy/memset/memmove)` under `CONFIG_HAVE_EFFICIENT_UNALIGNED_STRING_OPS`, plus unconditional exports for compare/copy/length string ops.
- Dependencies/integration: ties assembly routines into the kernel symbol namespace.
- Risks: conditional exports must match built objects.
- Study notes: build/export policy file, not implementation.
