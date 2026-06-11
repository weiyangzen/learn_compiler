# Research: sources/bpf-next/arch/sparc/include/uapi/asm/perfctr.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/perfctr.h`
Purpose: obsolete SPARC performance-counter syscall API and event encodings. Important symbols: `enum perfctr_opcode`, privilege bits, Ultra-I/II/III PIC selector fields, and `vcounter_struct`. Integration/risk/study: the header explicitly says to use `perf_events` now; remaining content is historical ABI for old tooling.
