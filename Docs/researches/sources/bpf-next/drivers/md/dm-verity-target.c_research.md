# Research: sources/bpf-next/drivers/md/dm-verity-target.c

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-verity-target.c`
- Purpose: main dm-verity target implementation: constructor/destructor, read mapping, hash-tree verification, FEC fallback wiring, prefetching, error policy, status reporting, and optional LSM root-hash exposure.
- Important symbols/configuration: module params `prefetch_cluster` and `use_bh_bytes`; static key `use_bh_wq_enabled`; `struct buffer_aux` caches `hash_verified`; `verity_hash()` supports a SHA-256 library fast path and generic shash fallback; `verity_verify_level()` verifies/caches hash blocks and can invoke FEC or return `-EAGAIN` in BH context; `verity_verify_io()` hashes mapped data blocks, optionally in pairs via `sha256_finup_2x`.
- I/O path: `verity_map()` remaps read bios to the data device, stores per-bio context in `struct dm_verity_io`, triggers hash prefetch, and submits the bio; `verity_end_io()` decides whether to verify immediately in BH/system BH workqueue or normal `verify_wq`; `verity_finish_io()` restores `bi_end_io`, handles I/O-error policy, and ends the bio.
- Constructor/config parsing: `verity_ctr()` parses the 10 mandatory table args, then optional modifiers via `verity_parse_opt_args()` including mode/error mode, zero-block optimization, check-at-most-once bitset, BH verification, FEC, and root-hash signature verification; it computes tree geometry in `hash_level_block[]`, allocates bufio/workqueue/io client/mempools, and initializes FEC if enabled.
- Dependencies: `dm-verity.h`, `dm-verity-fec.h`, `dm-verity-verify-sig.h`, `dm-audit.h`, Linux crypto SHA APIs, workqueues, bufio, DM target APIs, optional security hooks.
- Integration role: this is the target module registered as `"verity"`, exporting `dm_is_verity_target()`, `dm_verity_get_mode()`, and `dm_verity_get_root_digest()` for other subsystems such as loadpin.
- Risks: mixed execution contexts are central here. Several paths must fall back from softirq/BH context to process context because FEC and some bufio/error handling may sleep. Verification caching (`hash_verified`, `validated_blocks`) is intentionally lockless/relaxed. Constructor parsing is complex and option ordering matters.
- Study notes: read in this order: `verity_ctr()`, `verity_map()/verity_end_io()`, `verity_hash_for_block()/verity_verify_level()`, then error/FEC paths. This file defines most behavior visible to userspace.
