# Research: sources/bpf-next/lib/reed_solomon/reed_solomon.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/reed_solomon/reed_solomon.c`
- Purpose: runtime-configurable generic Reed-Solomon library: codec construction/caching, control allocation, and typed encode/decode wrappers.
- Important symbols: `codec_init()`, `free_rs()`, `init_rs_internal()`, `init_rs_gfp()`, `init_rs_non_canonical()`, and wrapper exports `encode_rs8/16`, `decode_rs8/16`.
- Dependencies/config: uses global `codec_list` protected by `rslistlock`; builds GF tables from either `gfpoly` or `gffunc`; includes `encode_rs.c` / `decode_rs.c` into wrapper functions gated by config macros.
- Integration role: central ownership layer for RS codecs so multiple users can share immutable lookup tables while keeping per-instance decode buffers in `rs_control`.
- Risks: `rs_control` decode buffers are not concurrency-safe for parallel decoding on one instance; codec construction can be expensive and is intended for init-time use, not hot paths.
- Study notes: `codec_init()` verifies primitiveness by checking the field sequence cycles back to `alpha_to[0]`; generator polynomial is stored in index form for faster encoding.
