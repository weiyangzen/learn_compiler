# Research: sources/bpf-next/fs/ocfs2/journal.h

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/journal.h`
- Purpose: declares journal/recovery APIs, journal state structs, checkpoint helpers, and the transaction-credit model used across OCFS2 metadata operations.
- Important symbols/config: `struct ocfs2_journal` stores JBD2 state, inode/buffer, transaction counters, barrier, and recovery cleanup work; inline helpers manage monotonically increasing `j_trans_id`, cache-object checkpoint state, and inode “newness”; large credit macros encode expected metadata cost for unlink/rename/xattr/refcount/extend/etc.
- Dependencies/integration: used by almost every metadata mutator; exposes typed `ocfs2_journal_access_*()` entrypoints so callers get the correct checksum trigger for each on-disk structure class.
- Risks/study notes: comments explicitly warn about the `journal_access`/`journal_dirty` contract and transaction restarts; credit macros are worst-case budgeting, not exact accounting; checkpoint helpers rely on cache objects recording the last transaction touching them.
