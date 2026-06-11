# Research: sources/bpf-next/fs/ubifs/journal.c

Source group: `group-003676-7843697aa273`
Grouped report: `Docs/researches/groups/group-003676-7843697aa273_research.md`

## `sources/bpf-next/fs/ubifs/journal.c`
- Purpose: implements UBIFS journal write-side operations: reserving bud space, writing grouped nodes to journal heads, and updating TNC/orphan state atomically enough for recovery.
- Important symbols/config: the journal is multi-headed; `BASEHD` carries inode/dentry/truncation metadata, `DATAHD` carries data nodes, and `GCHD` is reserved elsewhere. `make_reservation()` combines commit lock management with space reservation and can trigger GC/commit retries; extensive authenticated-mode support adds per-group auth nodes.
- Core flow: `reserve_space()` / `make_reservation()` find or create bud space, possibly invoking GC and commit. `write_head()` hashes grouped nodes if authentication is enabled, writes through the target wbuf, and optionally syncs. Higher-level journal ops include `ubifs_jnl_update()`, `ubifs_jnl_write_data()`, `ubifs_jnl_write_inode()`, `ubifs_jnl_rename()`, `ubifs_jnl_xrename()`, `ubifs_jnl_truncate()`, and xattr-specific mutations.
- Dependencies: journal heads/wbufs, log references (`ubifs_add_bud_to_log()`), TNC insertion/removal/range operations, orphan handling, compression/encryption, fscrypt name handling, and budgeting/commit serialization via `c->commit_sem`.
- Integration role: this is the central mutation path for UBIFS metadata and data persistence. It transforms VFS operations into ordered on-flash node groups plus matching TNC updates, with grouping choices designed to satisfy `fsync()` expectations and recovery replay rules.
- Risks/study notes: failure handling is intricate because media writes and TNC updates are separate phases; many paths switch the FS to read-only on post-write metadata failures. Reservation queuing (`need_wait_space`, waitqueue helpers) is a concurrency throttle for pathological contention. Group-node ordering is semantically important: e.g. host inode written last for xattr/fsync visibility, deletion/orphan sequencing for crash recovery.
