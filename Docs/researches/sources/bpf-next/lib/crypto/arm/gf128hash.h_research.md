# Research: sources/bpf-next/lib/crypto/arm/gf128hash.h

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/gf128hash.h`
ARM GHASH dispatch layer backed by a NEON implementation named `pmull_ghash_update_p8()`. `ghash_blocks_arch()` uses the NEON path when `have_neon` and `may_use_simd()` are true, chunking to 4 KiB of GHASH blocks per SIMD section, otherwise calling `ghash_blocks_generic()`. Important subtlety: despite the function name, the implementation here uses polynomial multiply via `vmull.p8`, not ARMv8 PMULL instructions. Risk is mainly naming confusion and dependence on the `struct ghash_key`/`polyval_elem` layout.
