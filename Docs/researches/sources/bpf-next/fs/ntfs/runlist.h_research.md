# Research: sources/bpf-next/fs/ntfs/runlist.h

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/runlist.h`
Purpose: runlist data model and exported APIs.

Important symbols/configuration:
- `struct runlist_element { vcn, lcn, length }`.
- `struct runlist { rl, lock, count, rl_hint }`.
- Sentinel LCN values: `LCN_DELALLOC=-1`, `LCN_HOLE=-2`, `LCN_RL_NOT_MAPPED=-3`, `LCN_ENOENT=-4`, plus error-like sentinels.
- API declarations for merge, mapping-pair conversion, truncation, sparse/compressed queries, and range edits.
- `ntfs_init_runlist()` initializes semaphore/count/hint.

Integration role:
- Shared contract for all non-resident attribute mapping code.

Study notes:
- The sentinel ordering matters: many call sites test ranges such as `lcn >= LCN_HOLE` or `< LCN_HOLE`.
- `rl_hint` exists but is unused in the visible implementation here; look elsewhere for cache usage.
