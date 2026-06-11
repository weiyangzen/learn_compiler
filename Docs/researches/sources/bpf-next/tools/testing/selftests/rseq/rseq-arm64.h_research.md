# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-arm64.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-arm64.h`
- Purpose: AArch64 backend definitions for signature, barriers, load-acquire/store-release helpers, metadata emission, and macroized instruction building blocks.
- Important symbols: `RSEQ_SIG_CODE`, `RSEQ_SIG_DATA`, `RSEQ_ASM_TMP_REG*`, `RSEQ_ASM_OP_*` family, and repeated inclusion of `rseq-arm64-bits.h`.
- Dependencies/integration: selected by `rseq.h` for `__AARCH64EL__`. Supplies the macro vocabulary consumed by `rseq-arm64-bits.h`.
- Risks: endianness split between code and data is explicitly handled; missing that would make abort signatures wrong on big-endian AArch64. Barrier selection matters for release variants and standalone lock/unlock helpers.
- Study notes: the `RSEQ_ASM_OP_*` layer is the main architecture abstraction. It makes it easier to reason about protocol steps independently from exact encoding.
