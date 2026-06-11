# Research: sources/bpf-next/include/linux/buffer_head.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/buffer_head.h`
Purpose: main buffer-head API and state bit definitions for legacy block/filesystem buffering. Important symbols are `enum bh_state_bits`, `struct buffer_head`, generated bit helpers (`set_buffer_*`, `buffer_*`), IO helpers (`submit_bh`, `__bh_read`, `unlock_buffer`), buffer-head backed address_space helpers, and CONFIG-gated migration/LRU helpers. Dependencies span block, fs, page/folio, waitqueue, and atomic APIs; integration role is compatibility glue between old buffer-head users and the modern bio/folio/block layers. Risks/study notes: the header mixes modern folio language with legacy page constructs, memory-ordering around `BH_Uptodate` is subtle, and many helpers require specific lock/sleeping context discipline.
