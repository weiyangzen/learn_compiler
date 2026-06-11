# Research: sources/bpf-next/drivers/md/dm-verity-fec.c

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-verity-fec.c`
- Purpose: forward error correction support for dm-verity using Reed-Solomon parity blocks to recover corrupted data or metadata blocks.
- Important symbols/configuration: `fec_max_nbufs()` sizes deinterleave buffers from `data_dev_block_bits` and `DM_VERITY_FEC_BUF_RS_BITS`; `fec_read_bufs()` reads/deinterleaves message bytes and optionally locates erasures via hash mismatches; `fec_decode_bufs()` pulls parity bytes and calls `decode_rs8()`; `verity_fec_decode()` performs up to two decode passes, first without erasures then with them.
- Allocation/lifecycle: `fec_alloc_and_init_io()` lazily allocates per-bio FEC state from mempools; `__verity_fec_finish_io()` releases it; `verity_fec_ctr_alloc()`/`verity_fec_ctr()` allocate global FEC config, bufio clients, caches, and mempools; `verity_fec_dtr()` tears them down.
- Dependencies: `dm-verity.h`, bufio, mempools, kernel Reed-Solomon library (`rslib`), and verity hashing helpers (`verity_hash`, `verity_hash_for_block`) for erasure detection and post-correction validation.
- Integration role: optional recovery backend invoked by dm-verity when normal verification or metadata reads fail. It also contributes status-table output and target constructor option parsing.
- Risks: performance-sensitive and memory-heavy; parity-byte addressing spans blocks when `roots` is not a power-of-two-related divisor, so the boundary logic in `fec_decode_bufs()` is subtle; correctness critically depends on the final digest recheck before returning corrected data.
- Study notes: follow the flow `verity_fec_decode() -> fec_decode() -> fec_read_bufs()/fec_decode_bufs()`. The deinterleaving layout is the main concept to internalize.
