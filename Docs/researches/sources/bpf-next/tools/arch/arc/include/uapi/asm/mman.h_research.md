# Research: sources/bpf-next/tools/arch/arc/include/uapi/asm/mman.h

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/tools/arch/arc/include/uapi/asm/mman.h`
- Purpose: ARC `mman` compatibility shim for tools.
- Important symbols/configuration: includes generic `mman.h`, defines missing `MAP_32BIT` as `0`.
- Dependencies: `uapi/asm-generic/mman.h`.
- Integration role: minimal fixup for code expecting `MAP_32BIT`.
- Risks: semantic no-op fallback may hide unsupported feature assumptions.
- Study notes: intentionally tiny.
