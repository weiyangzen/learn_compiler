# Research: sources/bpf-next/block/blk-lib.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-lib.c`
- Purpose: exported generic block helpers for discard, zeroout, and secure erase bio generation/submission.
- Important symbols: `blk_alloc_discard_bio()`, `__blkdev_issue_discard()`, `blkdev_issue_discard()`, `__blkdev_issue_zeroout()`, `blkdev_issue_zeroout()`, `blkdev_issue_secure_erase()`.
- Discard path: `bio_discard_limit()` aligns work to discard granularity and partition offset, then helpers split large ranges into chained discard bios and submit under a plug.
- Zeroing path: prefers `REQ_OP_WRITE_ZEROES` via `bio_write_zeroes_limit()` / `__blkdev_issue_write_zeroes()`, with page-backed fallback via `largest_zero_folio()` unless `BLKDEV_ZERO_NOFALLBACK` is set.
- Validation: zeroout and secure erase enforce logical-block alignment and reject read-only devices. WRITE ZEROES support is treated as runtime-variable; I/O failure may downgrade support and convert errors to `-EOPNOTSUPP`.
- Integration role: low-level utility layer used by higher block/filesystem code; most user-visible entry points are exported symbols.
- Risks: subtle runtime capability changes for WRITE ZEROES, alignment requirements, and large loops relying on `cond_resched()` for latency. `__blkdev_issue_zeroout()` returns success after building bios; completion errors surface later through submit/wait wrappers.
- Study notes: compare paired internal/public APIs: `__blkdev_issue_*` build/chain bios, public `blkdev_issue_*` variants own plugging and synchronous submission.
