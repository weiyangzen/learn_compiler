# Research: sources/bpf-next/fs/jbd2/recovery.c

Source group: `group-003596-1fef3579c212`
Grouped report: `Docs/researches/groups/group-003596-1fef3579c212_research.md`

## `sources/bpf-next/fs/jbd2/recovery.c`
- Purpose: journal replay engine for mount-time recovery, including full journal scan, revoke pass, replay pass, and fast-commit replay callback dispatch.
- Important symbols: `jbd2_journal_recover()` runs `PASS_SCAN`, `PASS_REVOKE`, `PASS_REPLAY`; `do_one_pass()` is the transaction walker; `jread()` performs mapped journal block reads with readahead; `jbd2_do_replay()` copies logged blocks back to `j_fs_dev`; `scan_revoke_records()` populates revoke state; `fc_do_one_pass()` delegates fast-commit replay to `j_fc_replay_callback`.
- Dependencies/configuration: depends on `jbd2_journal_bmap()`, revoke APIs from `revoke.c`, checksum helpers, `buffer_head` I/O, and journal feature bits for checksum, 64-bit tags, async commit, and fast commit. Kernel build enables direct blockdev readahead and final `sync_blockdev()` / optional `blkdev_issue_flush()`.
- Integration role: consumes state loaded by `journal.c`, uses revoke tables from `revoke.c`, and establishes the post-recovery transaction/head position that later normal transaction processing uses.
- Risks: stale-vs-corrupt detection uses commit-time monotonicity heuristics after checksum failures, so reasoning is subtle; partial commit blocks may be treated as acceptable in one path; replay writes are only made durable by later sync/flush at the end of recovery; incorrect tag counting or wrap handling would shift the whole replay stream.
- Study notes: trace `PASS_SCAN` first because it defines `info.end_transaction` and `info.head_block`; then inspect how descriptor tags, revoke blocks, and commit blocks advance `next_log_block`.
