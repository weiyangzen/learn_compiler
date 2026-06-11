# Research: sources/bpf-next/include/linux/folio_queue.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/folio_queue.h`
- Purpose: segmented queue abstraction built on `folio_batch`, adding per-slot order metadata and two independent mark bitmaps.
- Important symbols:
  - `struct folio_queue` with embedded `folio_batch vec`, `orders[]`, `next/prev`, `marks`, `marks2`, tracing IDs.
  - Helpers for init, capacity/count/full, mark/set/clear for two mark classes, append/append_mark, fetch folio/order/size, and clear.
  - Compile-time guard that `FOLIO_BATCH_SIZE <= BITS_PER_LONG`.
- Dependencies: `folio_batch.h`, `mm.h`, bit operations, `folio_order()`, `PAGE_SIZE`.
- Integration role: richer queue segment for netfs/readahead-style pipelines where folios move through stages and need per-entry state.
- Risks: append helpers blindly increment `vec.nr`; capacity enforcement is external. Comments mention “third marks” in `folioq_append_mark()` but the struct only has two mark bitmaps, suggesting comment drift.
- Study notes: explicit `next/prev` instead of `list_head` is a deliberate lockless-tail/head design choice.
