# Research: sources/bpf-next/tools/arch/alpha/include/uapi/asm/bitsperlong.h

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/tools/arch/alpha/include/uapi/asm/bitsperlong.h`
- Purpose: UAPI compatibility header for Alpha word size.
- Important symbols/configuration: `__BITS_PER_LONG 64`, then includes `asm-generic/bitsperlong.h`.
- Dependencies: asm-generic UAPI infrastructure.
- Integration role: ensures tools compile with Alpha-appropriate long width.
- Risks: none visible.
- Study notes: pure ABI-definition header.
