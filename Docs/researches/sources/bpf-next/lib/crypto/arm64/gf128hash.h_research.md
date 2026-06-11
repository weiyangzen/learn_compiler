# Research: sources/bpf-next/lib/crypto/arm64/gf128hash.h

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/gf128hash.h`
- Purpose: arm64 acceleration glue for GHASH and POLYVAL.
- Important symbols/config: static keys `have_asimd` and `have_pmull`; `polyval_preparekey_arch()` precomputes 8 powers of `h`; `ghash_mul_arch`, `polyval_mul_arch`, `ghash_blocks_arch`, and `polyval_blocks_arch` select PMULL/ASIMD or generic fallbacks; `gf128hash_mod_init_arch()` probes `ASIMD` and `PMULL`.
- Dependencies: PMULL assembly entry points and generic `polyval_*`/`ghash_*` helpers.
- Integration role: central dispatch/precomputation layer shared by GHASH and POLYVAL users.
- Risks: precomputed `h_powers` ordering is reverse-indexed (`h^8` ... `h^1` with the last slot holding the base key initially); callers and assembly must agree on that exact layout.
- Study notes: a notable fallback is using `pmull_ghash_update_p8()` to implement a single POLYVAL multiply when PMULL is unavailable but ASIMD is available.
