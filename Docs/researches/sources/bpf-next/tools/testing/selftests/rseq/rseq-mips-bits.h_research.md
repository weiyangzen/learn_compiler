# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-mips-bits.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-mips-bits.h`
- Purpose: MIPS implementation of templated rseq primitives, including relaxed/release variants and memcpy helpers.
- Important symbols: template-generated `rseq_*` functions; uses MIPS width macros like `LONG_L`, `LONG_S`, `LONG_ADDI`.
- Dependencies/integration: included by `rseq-mips.h`; depends on MIPS-specific section emitters, signature macros, and width selection.
- Risks: scratch register usage (`$4`) and explicit teardown in memcpy path are ABI-sensitive. Correctness differs between 32-bit and 64-bit through macros rather than separate source files.
- Study notes: good example of how the same logical primitive is adapted across variable word sizes and mixed endianness handling.
