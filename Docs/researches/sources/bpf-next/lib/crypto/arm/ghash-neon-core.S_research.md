# Research: sources/bpf-next/lib/crypto/arm/ghash-neon-core.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/ghash-neon-core.S`
Implements `pmull_ghash_update_p8()` using NEON `vmull.p8` to emulate 64x64 polynomial multiplication and reduction in GF(2^128). Core pieces are `__pmull_p8`, `__pmull_reduce_p8`, and `ghash_update`; the code byte-swaps on big-endian, precomputes shifted versions of the hash subkey halves, XORs input blocks into the accumulator, multiplies, reduces, and writes back the updated hash. Dependencies are NEON, GHASH/polynomial layout, and the ARM dispatch header. Risks are correctness sensitivity in the polynomial reduction and macro register aliasing; it is performance-focused arithmetic code with little guardrail structure.
