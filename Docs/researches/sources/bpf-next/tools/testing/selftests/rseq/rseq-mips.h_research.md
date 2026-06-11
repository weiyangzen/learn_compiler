# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-mips.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-mips.h`
- Purpose: MIPS backend glue: chooses `RSEQ_SIG`, barrier semantics, word-size helpers, section metadata, and template instantiations.
- Important symbols: `RSEQ_SIG`, `LONG*`/`U32_U64_PAD`, `RSEQ_ASM_DEFINE_*`, `RSEQ_ASM_CMP_CPU_ID`.
- Dependencies/integration: included from `rseq.h` for `__mips__`; drives `rseq-mips-bits.h`.
- Risks: nanoMIPS/microMIPS signature encoding is endian-sensitive; table/exit-point encoding differs between 32/64-bit and must match kernel expectations.
- Study notes: comments document why the signature differs across MIPS ISA encodings, which is easy to miss if only reading the asm bodies.
