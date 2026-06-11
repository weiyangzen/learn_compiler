# Research: sources/bpf-next/include/linux/siphash.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/siphash.h`
- Purpose: kernel API for SipHash-2-4 and HalfSipHash-based keyed hashing, with fast paths for fixed-size inputs and alignment-sensitive dispatch.
- Important symbols: `siphash_key_t`, `hsiphash_key_t`, `siphash()` / `hsiphash()`, fixed-arity helpers like `siphash_1u64()` and `hsiphash_4u32()`, zero-key check, and raw permutation macros/constants.
- Dependencies/configuration: depends on endian conversion helpers, rotation helpers, and `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` for choosing aligned vs unaligned implementations.
- Integration role: subsystems can hash attacker-controlled short inputs safely with a secret key, especially for hashtables and protocol IDs.
- Risks: comments explicitly distinguish secure SipHash2-4 from the weaker HalfSipHash/SipHash1-3 family; misuse of raw permutation macros is discouraged; aligned fast paths assume little-endian load interpretation via `__le64`/`__le32`.
- Study notes: constant-length dispatch via `__builtin_constant_p(len)` is an important performance feature visible directly in the inline wrappers.
