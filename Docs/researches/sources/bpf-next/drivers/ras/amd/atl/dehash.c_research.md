# Research: sources/bpf-next/drivers/ras/amd/atl/dehash.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/dehash.c`
- Purpose: reverses hardware address hashing for multiple AMD Data Fabric generations and interleave modes.
- Important symbols: per-generation/mode helpers `df2_dehash_addr`, `df3_dehash_addr`, `df3_6chan_dehash_addr`, `df4_dehash_addr`, `df4p5_dehash_addr`, `mi300_dehash_addr`; dispatcher `dehash_address()`.
- Dependencies: consumes `addr_ctx.map` fields populated earlier, `df_cfg.rev`, and many register-field macros from `reg_fields.h` via `internal.h`.
- Integration role: post-denormalization stage in ATL’s address translation pipeline. It transforms SPA candidates by flipping hashed interleave bits back to their physical values.
- Risks: behavior is heavily mode-specific; several modes intentionally no-op because hashing is handled elsewhere or absent; MI300 path mixes channel and die-bit handling and assumes specific hashed bit layouts documented in comments.
- Study notes: the switch in `dehash_address()` is the best summary of which interleave modes are power-of-two, non-power-of-two, or special-cased by earlier stages.
