# Research: sources/bpf-next/fs/smb/client/dfs_cache.h

Source group: `group-003660-88ce5f94dec8`
Grouped report: `Docs/researches/groups/group-003660-88ce5f94dec8_research.md`

## `sources/bpf-next/fs/smb/client/dfs_cache.h`
- Purpose: public DFS cache API and target-list iterator definitions.
- Important symbols: `struct dfs_cache_tgt_list`, `struct dfs_cache_tgt_iterator`, `DFS_CACHE_TGT_LIST()` convenience macro, and helpers for iterating/freeing targets (`dfs_cache_get_tgt_iterator`, `dfs_cache_get_next_tgt`, `dfs_cache_free_tgts`).
- Dependencies: exposes interfaces to callers in mount/reconnect/tree-connect code without revealing `cache_entry` internals.
- Integration role: this header is the contract that lets `connect.c`, `dfs.c`, and inline helpers in `dfs.h` consume cached referrals and target lists uniformly.
- Risks: ownership is manual. Returned iterators own duplicated strings and must be freed with `dfs_cache_free_tgts()`. Callers also rely on canonical-path preconditions for the `noreq_*` APIs.
- Study notes: the interface is split deliberately between request-capable lookup (`dfs_cache_find`) and no-network lookup/update (`dfs_cache_noreq_*`), which matters for reconnect paths that cannot safely block on new DFS queries.
