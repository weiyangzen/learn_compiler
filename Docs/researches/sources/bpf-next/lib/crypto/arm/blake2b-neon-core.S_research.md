# Research: sources/bpf-next/lib/crypto/arm/blake2b-neon-core.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/blake2b-neon-core.S`
NEON-optimized `blake2b_compress_neon()` processing one or more BLAKE2b blocks with the full 16-word state and message held in NEON registers. The `_blake2b_round` macro encodes the sigma schedule, uses table-driven byte rotates for 24/16-bit rotations, shift-based rotates for 63-bit rotations, and spills part of the message to aligned stack scratch to free temporary NEON registers. Dependencies are NEON availability, the BLAKE2b IV embedded in `.rodata`, and the `struct blake2b_ctx` field layout (`h`, `t`, `f`). Risks are high implementation complexity and sensitivity to counter carry handling, stack alignment, and register reuse; study it together with `arm/blake2b.h` for dispatch context.
