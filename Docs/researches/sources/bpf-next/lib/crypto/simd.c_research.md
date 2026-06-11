# Research: sources/bpf-next/lib/crypto/simd.c

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/simd.c`
- Purpose: test utility exposing a per-CPU flag to disable crypto SIMD paths during testing.
- Important symbols: `DEFINE_PER_CPU(bool, crypto_simd_disabled_for_test)` and `EXPORT_PER_CPU_SYMBOL_GPL`.
- Dependencies/integration: includes `<crypto/internal/simd.h>`; likely read by crypto SIMD dispatch code elsewhere.
- Risks: only a flag definition is visible here; semantics depend on external consumers.
- Study notes: this is infrastructure for negative-path testing rather than an algorithm implementation.
