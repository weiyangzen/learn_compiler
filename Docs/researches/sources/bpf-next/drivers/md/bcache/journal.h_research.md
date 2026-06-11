# Research: sources/bpf-next/drivers/md/bcache/journal.h

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/journal.h`
Purpose: journal design notes, on-heap/on-stack journal data structures, and external journal API.
Important symbols/configuration: `struct journal_replay`, `struct journal_write`, `struct journal`, `struct journal_device`; constants `JSET_BITS`, `BTREE_FLUSH_NR`, `JOURNAL_PIN`, and `journal_full()`.
Dependencies/integration: embedded `struct journal` lives in `cache_set`; `journal_device` lives in `cache`; APIs are used by request paths, btree writes, and cache-set startup/recovery.
Risks: the documented design explicitly relies on journal entries never spanning buckets and on FIFO refcounts being safely decrementable without resizing.
Study notes: this header’s comments explain why oldest-open-journal tracking exists and why btree dirty-node flushing is the backpressure mechanism when the journal fills.
