# Research: sources/bpf-next/fs/verity/hash_algs.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/hash_algs.c`
Purpose: enumerates supported hash algorithms and provides the low-level hashing helpers used throughout fs-verity.

- Important symbols: `fsverity_hash_algs[]` currently exposes SHA-256 and SHA-512; `fsverity_get_hash_alg()` validates algorithm numbers; `fsverity_prepare_hash_state()` precomputes salted initial state padded to compression-block size; `fsverity_hash_block()` and `fsverity_hash_buffer()` do the actual hashing; `fsverity_check_hash_algs()` asserts invariants at init.
- Dependencies: SHA-256/SHA-512 library APIs and `hash_digest_size[]`.
- Integration role: central crypto abstraction for tree construction, verification, descriptor digesting, and metadata parsing.
- Risks: code assumes supported digests and hash block sizes are powers of two; unsupported `algo_id` paths `BUG()`/`WARN_ON_ONCE()`. Salt padding is performance-driven and must stay consistent with the verification side.
- Study notes: the distinction between `FS_VERITY_HASH_ALG_*` numbering and generic `HASH_ALGO_*` is explicit and easy to mix up.
