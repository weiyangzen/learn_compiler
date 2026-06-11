# Research: sources/bpf-next/include/crypto/internal/simd.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/simd.h`
Shared SIMD-usage helpers for crypto code. It exposes registration wrappers for SIMD-compatible AEADs and defines `crypto_simd_usable()`, which conditionally disables SIMD during full self-tests via a per-CPU flag. Integration role is gating vectorized fast paths safely; the key study point is that self-tests can intentionally force scalar fallbacks.
