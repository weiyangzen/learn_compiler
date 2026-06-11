# Research: sources/bpf-next/lib/crypto/x86/sha512-ssse3-asm.S

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/crypto/x86/sha512-ssse3-asm.S`
- Purpose: SSSE3 x86_64 SHA-512 transform, exporting `sha512_transform_ssse3(state, data, nblocks)` as an older SIMD fallback.
- Important symbols: scalar round macro `SHA512_Round`, combined scheduler/round macro `SHA512_2Sched_2Round_sse`, stack arrays `W_t(i)` and `WK_2(i)` for the 80-word schedule and two-entry round staging.
- Dependencies/configuration: includes `<linux/linkage.h>`; uses SSSE3 `pshufb` for big-endian byte swapping and SSE integer ops for pairwise message-schedule generation; embeds `XMM_QWORD_BSWAP` and `K512`.
- Integration role: loads digest words, byte-swaps each 128-bit chunk of input, overlaps two-round scalar compression with two-word SIMD schedule generation, updates digest per block, and advances `msg`/`msglen`.
- Risks/study notes: stack footprint is larger than AVX2 because the whole schedule is materialized; the `.rept 80/2 + 1` structure intentionally lets the scheduler lead the round code by one iteration, which is easy to misread during maintenance.
