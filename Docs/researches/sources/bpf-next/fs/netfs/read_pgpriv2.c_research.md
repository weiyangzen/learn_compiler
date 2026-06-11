# Research: sources/bpf-next/fs/netfs/read_pgpriv2.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/read_pgpriv2.c`
Purpose: deprecated path for copying freshly read folios into cache by using `PG_private_2` as a temporary marker. Important symbols: `netfs_pgpriv2_copy_to_cache()`, `netfs_pgpriv2_end_copy_to_cache()`, and `netfs_pgpriv2_unlock_copied_folios()`. Dependencies/integration: builds a secondary write request via `netfs_create_write_req()` and streams folios into writeback-style cache writes. Risk/study note: explicitly marked `[DEPRECATED]`; useful mostly to understand legacy copy-to-cache flow and remaining technical debt.
