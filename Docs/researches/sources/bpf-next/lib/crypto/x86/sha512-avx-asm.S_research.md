# Research: sources/bpf-next/lib/crypto/x86/sha512-avx-asm.S

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/sha512-avx-asm.S`
- AVX SHA-512 compression function for x86_64; processes one 128-byte block at a time and schedules message words two 64-bit lanes at a time with AVX XMM instructions.
- Core macros are `SHA512_Round` for a single scalar round, `SHA512_2Sched_2Round_avx` for overlapping two rounds with generation of the next two `W` values, and `RotateState`/`RORQ` for register management and rotates.
- Public symbol `sha512_transform_avx` allocates stack for all 80 schedule words plus a tiny `WK` buffer, byte-swaps incoming qwords with `XMM_QWORD_BSWAP`, pre-adds `K512`, and updates the digest after each block.
- Dependencies visible here are only the SysV ABI and the large mergeable `K512` constant table; higher-level CPU/FPU selection is outside this snippet.
- Risks/study notes: the scheduler intentionally leads hashing by one iteration, which makes control flow harder to reason about; this file is also more scalar-heavy than the SHA-256 AVX code, so performance and correctness both hinge on the exact interleaving chosen.
