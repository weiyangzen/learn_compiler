# Research: sources/bpf-next/lib/bch.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/bch.c`
- Purpose: runtime-configurable binary BCH ECC library with encode/decode, syndrome generation, error locator solving, and table initialization.
- Important symbols: public API `bch_init()`, `bch_free()`, `bch_encode()`, `bch_decode()`; GF helpers (`gf_mul`, `gf_div`, `a_pow`); decode pipeline (`compute_syndromes`, `compute_error_locator_polynomial`, `find_poly_roots`); init helpers (`build_gf_tables`, `compute_generator_polynomial`, `build_mod8_tables`, `build_deg2_base`).
- Dependencies/config: parameterized by `m`, `t`, optional primitive polynomial, and `swap_bits`; `CONFIG_BCH_CONST_PARAMS` can freeze parameters for optimization; depends on `linux/bch.h`, bit helpers, slab allocators, endianness helpers.
- Integration role: core ECC engine for storage/flash use cases, with support for incremental encoding and hardware-assisted decode flows that can precompute syndromes/ecc.
- Risks: algorithmic complexity and dense finite-field math make maintenance hard; many stack/local arrays are sized by max params; invalid params or unsupported degrees fail at init/decode time; comments note unsupported `m > 15`.
- Study notes: decode path is easier to follow as stages: ECC diff -> syndromes -> Berlekamp-Massey -> BTZ root finding -> bit-position postprocess. The factorization/root-finding code is the most specialized part.
