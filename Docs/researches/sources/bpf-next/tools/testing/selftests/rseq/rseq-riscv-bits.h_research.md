# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-riscv-bits.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-riscv-bits.h`
- Purpose: RISC-V implementation of templated rseq primitives, including `rseq_offset_deref_addv`.
- Important symbols: template-generated functions, `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV`, bytewise memcpy helper path.
- Dependencies/integration: included by `rseq-riscv.h`; uses helper macros for load/store, final store release, and dereference-add.
- Risks: assumes little-endian support only via the parent header; manual bytewise memcpy and explicit temp registers must remain restart-safe.
- Study notes: like OR1K, this backend exposes the offset-deref primitive required by the membarrier test.
