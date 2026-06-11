# Research: sources/bpf-next/arch/m68k/math-emu/fp_decode.h

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/math-emu/fp_decode.h`
Macro-heavy decoder toolkit for the FP emulator’s assembly files. It defines instruction-field extractors, addressing-mode decoders, indirect/extension-word handling, PC-relative options, and mode-specific register/address updates, all parameterized by flags like `do_fmovem`, `do_fmovem_cr`, `do_no_pc_mode`, and `do_fscc`. Integration role is foundational: `fp_scan.S`, `fp_move.S`, `fp_movem.S`, and `fp_cond.S` all rely on these macros, so any decode bug propagates broadly.
