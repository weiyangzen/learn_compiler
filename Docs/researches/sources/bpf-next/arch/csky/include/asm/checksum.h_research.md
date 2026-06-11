# Research: sources/bpf-next/arch/csky/include/asm/checksum.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/checksum.h`
- Purpose: architecture checksum helpers.
- Key symbols: `csum_fold()`, `csum_tcpudp_nofold()`.
- Dependencies/integration: uses inline asm carry/rotate instructions, then includes generic checksum helpers.
- Risks: endianness handling in pseudo-header accumulation is explicit and ABI-visible.
- Study notes: only the hot primitives are arch-specific.
