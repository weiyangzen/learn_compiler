# Research: sources/bpf-next/drivers/md/bcache/debug.c

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/debug.c`
Purpose: optional debug verification and debugfs dumping for bcache metadata.
Important symbols/configuration: under `CONFIG_BCACHE_DEBUG`, `bch_btree_verify()` rereads a node from disk and compares sorted in-memory vs on-disk contents; `bch_data_verify()` rereads data I/O and byte-compares buffers. Under `CONFIG_DEBUG_FS`, `bch_dump_*` exposes a key scan file per cache set.
Dependencies/integration: uses `verify_data`/`verify_ondisk` scratch buffers from btree cache setup, keybuf scan helpers from `btree.c`, and extent text formatting from `extents.c`.
Risks: debug verify can `panic()` on mismatch; readback verification serializes on `verify_lock` and waits on I/O, so it is intentionally intrusive.
Study notes: the debugfs dump path is a thin wrapper around `bch_keybuf_next_rescan()`, which makes it useful for understanding how keybuf iteration is intended to work.
