# Research: sources/bpf-next/lib/crypto/arm/sha1-armv7-neon.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm/sha1-armv7-neon.S`
- Purpose: hand-written ARMv7/NEON SHA-1 block transform, exported as `sha1_transform_neon(state, data, nblocks)`.
- Important symbols: `_R_F1.._R_F4` implement the four SHA-1 round functions; `W_PRECALC_00_15`, `WPRECALC_16_31_*`, and `WPRECALC_32_79_*` build the message schedule in NEON registers and spill `W[i] + K` words to the stack; `.LK_VEC` holds duplicated round constants.
- Dependencies/config: uses `ENTRY/ENDPROC` from `<linux/linkage.h>`, assembler helpers from `<asm/assembler.h>`, and `CONFIG_CPU_BIG_ENDIAN` via `ARM_LE(...)` to byte-swap input only on little-endian builds.
- Integration role: this is the arm32 fast path selected by `sha1.h` when kernel-mode SIMD is usable; it updates the in-memory chaining state directly.
- Risks: very macro-dense and pipeline-coupled; stack layout and round/message-schedule interleaving are fragile. The loop preloads the next block during rounds 64-79, so off-by-one or block-count bugs would be hard to debug. Endianness handling is implicit in `ARM_LE`.
- Study notes: read it as three phases: preload first 16 words, rounds 0-63 with rolling schedule generation, then rounds 64-79 plus either next-block preload or finalization.
