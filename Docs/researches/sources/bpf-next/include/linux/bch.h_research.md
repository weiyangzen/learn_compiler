# Research: sources/bpf-next/include/linux/bch.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bch.h`
- Purpose: public API and control structure for the generic BCH ECC library.
- Important symbols: `struct bch_control` stores field parameters (`m`, `t`, `n`, `ecc_bits`, `ecc_bytes`) and all lookup/work buffers; APIs are `bch_init`, `bch_free`, `bch_encode`, `bch_decode`.
- Dependencies: `linux/types.h`; internal type `struct gf_poly` is opaque from this header.
- Integration role: NAND/flash/storage code can instantiate runtime-configurable BCH codecs rather than baking a fixed polynomial/code layout.
- Risks: memory footprint and lifetime are nontrivial because `bch_control` owns many dynamically allocated tables/buffers. Callers must keep `swap_bits`, primitive polynomial choice, and data/ecc layout consistent across encode/decode.
- Study notes: `ecc_bits` versus `ecc_bytes` is the first thing to track; it signals exact generator degree versus allocated storage.
