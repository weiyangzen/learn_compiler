# Research: sources/bpf-next/block/blk-map.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-map.c`
- Purpose: maps user, kernel, or bvec-backed buffers into passthrough requests, choosing zero-copy when possible and bounce/copy paths when necessary.
- Important symbols: `struct bio_map_data`, `bio_copy_user_iov()`, `bio_map_user_iov()`, `blk_rq_map_user_iov()`, `blk_rq_unmap_user()`, `blk_rq_map_kern()`, `blk_rq_append_bio()`.
- User mapping: `blk_rq_map_user_iov()` decides between direct mapping and copying based on alignment, iterator type, DMA boundary constraints, and optional `rq_map_data`. Copy paths keep deep-copied iterator metadata in `bio->bi_private` for completion/unmap.
- Kernel mapping: `blk_rq_map_kern()` maps directly unless the buffer is misaligned or on the stack, in which case `bio_copy_kern()` allocates zeroed pages and copies data in/out on completion.
- Merge/append: `blk_rq_append_bio()` validates the bio against queue limits through `bio_split_io_at()` and then updates request segment accounting, tail linkage, and gap state.
- Integration role: central plumbing for SG_IO / passthrough style requests and block drivers expecting a filled request bio chain.
- Risks: unmap correctness depends on process context for readback (`current->mm`); direct-mapped pages must be released differently from copied pages; `-EREMOTEIO` from limit mismatch is translated to fallback or `-EINVAL` depending on call path.
- Study notes: the key mental split is “map” versus “copy”, with `bio->bi_private` indicating the copy/unmap bookkeeping path.
