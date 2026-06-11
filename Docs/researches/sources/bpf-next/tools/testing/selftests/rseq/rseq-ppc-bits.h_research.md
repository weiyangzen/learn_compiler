# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-ppc-bits.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-ppc-bits.h`
- Purpose: PowerPC implementation of rseq primitives, with relaxed/release variants and manual memcpy.
- Important symbols: template-generated functions and backend ops like `RSEQ_ASM_OP_R_MEMCPY`, `RSEQ_ASM_OP_R_LOADX`.
- Dependencies/integration: included by `rseq-ppc.h`; uses `r17` as a primary scratch register and optional compare-twice exit points.
- Risks: PowerPC memory-order distinctions (`sync` vs `lwsync`) are subtle; release variants rely on correct barrier selection. Hard-coded register usage increases ABI sensitivity.
- Study notes: worthwhile for studying how a backend integrates debugger metadata plus data-path operations while preserving rseq restart rules.
