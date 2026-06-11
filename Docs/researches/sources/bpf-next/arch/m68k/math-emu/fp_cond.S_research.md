# Research: sources/bpf-next/arch/m68k/math-emu/fp_cond.S

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/math-emu/fp_cond.S`
Assembly implementation for conditional FP instructions: `fscc`, `fdbcc`, `fbccw`, `fbccl`, plus `fp_compute_cond`. It depends on the decode macros in `fp_decode.h`, manipulates emulated FPSR bits (`NAN`, `Z`, `N`), and writes condition results to registers or memory via decoded addressing modes. Main risk/study point is that condition semantics are encoded manually in the jump table, so correctness depends on those bit-tests matching Motorola FPSR rules.
