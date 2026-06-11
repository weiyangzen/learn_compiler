# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-x86-bits.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-x86-bits.h`
- Purpose: x86/x86_64 implementation of templated rseq primitives, including `offset_deref_addv`.
- Important symbols: template-generated `rseq_*` helpers for both 64-bit and 32-bit subtargets; `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV` is defined under x86_64.
- Dependencies/integration: included by `rseq-x86.h`; directly uses thread-pointer-relative offsets (`RSEQ_CS_OFFSET`, `RSEQ_TEMPLATE_CPU_ID_OFFSET`) instead of `rseq_get_abi()` memory operands because of GCC/TLS asm issues.
- Risks: many paths depend on exact segment-relative addressing and compiler constraints. 32-bit release uses a locked dummy add as full barrier. The x86_64 offset-deref primitive performs an in-place add through a double indirection; this is exactly the primitive used by the membarrier test.
- Study notes: this backend is the most tightly coupled to `rseq_offset` and fixed ABI offsets; it is the clearest example of why `rseq-abi.h` layout stability matters.
