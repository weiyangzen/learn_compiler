# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-ppc.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-ppc.h`
- Purpose: PowerPC backend macro layer: signature, barriers, section emitters, load/store/cmp helpers, and template instantiation.
- Important symbols: `RSEQ_SIG`, `rseq_smp_lwsync`, `RSEQ_STORE_LONG`, `RSEQ_LOAD_LONG`, `RSEQ_ASM_DEFINE_ABORT`, `RSEQ_ASM_OP_*`.
- Dependencies/integration: included by `rseq.h`, feeds `rseq-ppc-bits.h`, and adapts behavior for PPC64 vs 32-bit.
- Risks: 32-bit comments note BE-only support for emitted metadata layout. Multiple relocation/address-construction paths must stay consistent with assembler/linker behavior.
- Study notes: the split between PPC64 and non-PPC64 definitions is important because the metadata format and pointer-size assumptions change materially.
