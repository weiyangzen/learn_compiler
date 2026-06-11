# Research: sources/bpf-next/lib/crypto/x86/sha512-avx2-asm.S

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/crypto/x86/sha512-avx2-asm.S`
- Purpose: AVX2/BMI2 x86_64 SHA-512 block transform, exporting `sha512_transform_rorx(state, data, nblocks)` for block-wise digest updates.
- Important symbols: extensive register aliases for SHA state (`a`..`h`) and YMM schedule lanes (`Y_0`..`Y_3`); core macros `FOUR_ROUNDS_AND_SCHED` and `DO_4ROUNDS`; helper macros for byte-swap, state rotation, and `vpalignr`-style schedule extraction.
- Dependencies/configuration: includes `<linux/linkage.h>`; relies on AVX2 vector ops plus BMI2 `rorx`; uses mergeable rodata sections for `K512`, `PSHUFFLE_BYTE_FLIP_MASK`, and `MASK_YMM_LO`.
- Integration role: processes one 128-byte SHA-512 block at a time, preloads state from `struct sha512_block_state`, computes 80 rounds in 4-round chunks, accumulates back into state, and finishes with `vzeroupper` to avoid AVX/SSE transition penalties.
- Risks/study notes: correctness depends on exact calling convention, stack alignment, and register alias rotation; comments say “1 block at a time, 4 lanes per block”, meaning SIMD is used for schedule parallelism, not multiple independent messages; any change to frame layout or macro sequencing is high-risk.
