# Research: sources/bpf-next/arch/sparc/include/asm/percpu_32.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/percpu_32.h`
Purpose: sparc32 percpu definition, delegated entirely to `asm-generic/percpu.h`. There are no SPARC-specific symbols here; integration is simply “use generic percpu implementation on 32-bit SPARC.” Study note: useful mostly as evidence that percpu special handling is only needed on sparc64.
