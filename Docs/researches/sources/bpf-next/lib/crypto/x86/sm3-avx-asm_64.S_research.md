# Research: sources/bpf-next/lib/crypto/x86/sm3-avx-asm_64.S

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/crypto/x86/sm3-avx-asm_64.S`
- Purpose: AVX/BMI2 x86_64 SM3 compression transform, exporting `sm3_transform_avx(state, data, nblocks)`.
- Important symbols: 64 round constants `K0..K63`, scalar round macros `R1`/`R2` built from `R`, logical macros `FF1/FF2` and `GG1/GG2`, and scheduling helpers `LOAD_W_XMM_*` plus `SCHED_W_*`.
- Dependencies/configuration: includes `<linux/linkage.h>` and `<asm/frame.h>`; uses AVX XMM operations and BMI2 `rorxl`; rodata contains `.Lbe32mask` for 32-bit word byte swapping.
- Integration role: loads 16 input words, byte-swaps and partially precalculates `W`/`W^W'` forms onto the stack, interleaves message expansion with all 64 SM3 rounds, XOR-folds the result into the chaining state, then loops over blocks.
- Risks/study notes: stack layout is part of the algorithm because expanded words are staged in ring-like regions (`IW_` and `XW_` address macros); final `vzeroall` and explicit zeroing stores suggest care about SIMD state and leftover schedule data.
