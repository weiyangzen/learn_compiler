# Research: sources/bpf-next/lib/crypto/curve25519-hacl64.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/curve25519-hacl64.c`
- Purpose: 64-bit/`u128`-optimized HACL*-derived Curve25519 scalar multiplication backend.
- Important symbols/config: low-level mask helpers `u64_eq_mask()`/`u64_gte_mask()`, field ops `fmul_fmul()`, `fsquare_fsquare_()`, `crecip()`, ladder helpers `point_swap_conditional()`, `addanddouble_fmonty()`, `ladder_cmult()`, formatting helpers `format_fexpand()`/`format_fcontract()`, public entry `curve25519_generic()`.
- Dependencies/integration: depends on `u128` support, `<crypto/curve25519.h>`, unaligned loads/stores, and explicit secret clamping. It is the alternative generic backend selected by build/compiler capabilities.
- Risks/study notes: code is more structured than the fiat32 variant but still machine-generated style. Constant-time behavior relies on mask-based swaps and fixed-operation ladders; correctness hinges on canonical field packing/unpacking and carry routines.
