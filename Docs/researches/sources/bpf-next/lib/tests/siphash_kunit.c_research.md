# Research: sources/bpf-next/lib/tests/siphash_kunit.c

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/siphash_kunit.c`
- Purpose: self-test for SipHash and HalfSipHash implementations against published reference vectors.
- Important symbols: `test_key_siphash`, `test_key_hsiphash`, `test_vectors_siphash[]`, `test_vectors_hsiphash[]`, macro `chk(...)`, and single test `siphash_test`.
- Dependencies/config: KUnit, `linux/siphash.h`, architecture-dependent `BITS_PER_LONG` selection for HalfSipHash vectors/key layout.
- Integration role: validates aligned and intentionally unaligned buffer hashing for input lengths 0..63, then specialized fixed-arity helpers like `siphash_1u64`, `siphash_4u32`, `hsiphash_4u32`.
- Risks/study notes: this is correctness-only and tightly coupled to exact reference vectors; any algorithm/ABI change will fail loudly and specifically.
