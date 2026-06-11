# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-riscv.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-riscv.h`
- Purpose: RISC-V backend definitions for signature selection, fences, word-size helpers, metadata emission, and instruction helper macros.
- Important symbols: `RSEQ_SIG`, `REG_L`, `REG_S`, `RSEQ_ASM_TMP_REG_*`, `RSEQ_ASM_OP_*`, repeated inclusion of `rseq-riscv-bits.h`.
- Dependencies/integration: selected by `rseq.h` for `__riscv`; depends on `<asm/fence.h>` and endianness macros.
- Risks: explicitly rejects big-endian; signature uses an illegal CSR write rather than `ebreak`, so kernel-side expectations depend on this exact uncommon instruction.
- Study notes: the comments explain why the signature choice differs from other architectures: distinguishability and guaranteed trap behavior.
