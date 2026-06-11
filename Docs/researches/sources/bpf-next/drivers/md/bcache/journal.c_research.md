# Research: sources/bpf-next/drivers/md/bcache/journal.c

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/journal.c`
Purpose: journal replay, marking, reclaim, flushing, and write staging for leaf-key updates and metadata root state.
Important symbols/configuration: replay helpers `journal_read_bucket()`, `bch_journal_read()`, `bch_journal_mark()`, `bch_journal_replay()`; live write path `bch_journal()`, `journal_wait_for_write()`, `journal_try_write()`, `journal_reclaim()`, `btree_flush_write()`.
Dependencies/integration: journal entries are `jset`s containing keys plus root/uuid/prio metadata; btree leaves keep journal pin refs, and reclaim may trigger targeted dirty-node flushes through `__bch_btree_node_write()`.
Risks: open-entry FIFO accounting is central and subtle; reclaim correctness depends on matching journal pin refs in dirty btree nodes; comments explicitly note that replace operations are not journaled and require compensating flush behavior.
Study notes: the main control loop is “append keys to current jset, hold FIFO ref, write journal entry, later flush btree nodes so refs drop and old journal buckets can be reclaimed.”
