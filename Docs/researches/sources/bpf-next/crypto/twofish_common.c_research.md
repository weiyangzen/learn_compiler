# Research: sources/bpf-next/crypto/twofish_common.c

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/crypto/twofish_common.c`
- Purpose: shared Twofish key-schedule implementation for C and assembly backends. It builds key-dependent S-boxes plus whitening/round subkeys in `struct twofish_ctx`.
- Important symbols: large static lookup tables `q0`, `q1`, `mds`, `poly_to_exp`, `exp_to_poly`, `calc_sb_tbl`; macro families `CALC_S`, `CALC_SB_*`, `CALC_K*`; exported entrypoints `__twofish_setkey()` and `twofish_setkey()`.
- Dependencies/integration: depends on `crypto/twofish.h` for `struct twofish_ctx` layout and CryptoAPI glue via `crypto_tfm_ctx()`. `twofish_generic.c` reuses this key setup.
- Risks: heavy macro expansion makes control/data flow hard to audit; key length validation only checks multiples of 8, so accepted lengths are effectively 16/24/32 because later code assumes enough bytes; correctness is table-driven and fragile to any table corruption or endian mistakes in context layout.
- Study notes: the comments are unusually valuable here; they explain the RS/MDS finite-field math and why tables are duplicated/unrolled. The 256-bit path computes extra S-vector words and uses deeper `q0/q1` nesting.
