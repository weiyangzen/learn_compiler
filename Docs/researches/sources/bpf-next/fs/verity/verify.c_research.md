# Research: sources/bpf-next/fs/verity/verify.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/verify.c`
Purpose: runtime data verification engine for fs-verity, including Merkle-tree readahead, data/hash verification, bitmap/page marking of verified hash blocks, and async verification workqueue support.

- Important symbols: `fsverity_readahead()` computes which Merkle pages will be needed for upcoming file pages; `verify_data_block()` walks up and down the Merkle path, caching verified intermediate hashes; `is_hash_block_verified()` uses either `PG_checked` or `hash_block_verified` bitmap depending on whether tree block size equals page size; `fsverity_verify_blocks()` verifies data already in a folio; `fsverity_verify_bio()` does the same for block-layer bios; `fsverity_enqueue_verify_work()` submits async work.
- Dependencies: `fsverity_info`/`merkle_tree_params`, filesystem `read_merkle_tree_page`/`readahead_merkle_tree` ops, SHA-256 dual-finup optimization, folio/page APIs, and optional block layer support.
- Integration role: this is the hot-path integrity checker used by verity-enabled filesystems during read and readahead completion.
- Risks: correctness relies on careful indexing math across data blocks, hash blocks, pages, and levels. The `PG_checked` plus bitmap scheme uses memory barriers for lockless concurrency and page-reinstantiation handling; mistakes here would allow stale unverified hash pages to be trusted. Corruption handling logs detailed diagnostics and fails reads.
- Study notes: the verified-hash caching strategy is the core performance optimization. Understand the two cases separately: `block_size == PAGE_SIZE` uses only `PG_checked`; sub-page blocks add the bitmap and page-instantiation invalidation logic.
