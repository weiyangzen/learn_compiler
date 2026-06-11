# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-x86.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-x86.h`
- Purpose: x86 backend macro layer with signature, hard-coded ABI offsets, memory barriers, metadata section emitters, and template instantiation.
- Important symbols/config: `RSEQ_SIG`, `RSEQ_CPU_ID_OFFSET`, `RSEQ_CS_OFFSET`, `RSEQ_MM_CID_OFFSET`, `RSEQ_ASM_TP_SEGMENT`, `RSEQ_ASM_DEFINE_ABORT`, repeated inclusion of `rseq-x86-bits.h`.
- Dependencies/integration: included from `rseq.h`; provides all x86-specific helper macros to the bits file. Hard-coded offsets correspond to fields in `struct rseq_abi`.
- Risks: the comment notes a GCC-8 asm/TLS optimization bug driving design choices. Any divergence between hard-coded offsets and `struct rseq_abi` layout is catastrophic. 32-bit and 64-bit have separate metadata encodings and fence semantics.
- Study notes: this is the backend most obviously optimized for real-world compiler quirks and glibc TLS layout.
