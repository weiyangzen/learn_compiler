# Research: sources/bpf-next/fs/xfs/xfs_iunlink_item.h

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_iunlink_item.h`
- Purpose: type and prototype definitions for the iunlink log item.
- Important symbols: `struct xfs_iunlink_item` stores the base `xfs_log_item`, target inode/perag, and old/new AG inode linkage values; `xfs_iunlink_log_inode` is the public constructor/attach function.
- Integration/dependencies: included by code that needs to enqueue unlinked-list pointer updates into a transaction.
- Risks: structure fields directly support precommit validation, so layout/meaning changes affect log-item behavior.
- Study notes: the header is small but makes the deferred-update design explicit.
