# Research: sources/bpf-next/fs/smb/client/dfs.c

Source group: `group-003660-88ce5f94dec8`
Grouped report: `Docs/researches/groups/group-003660-88ce5f94dec8_research.md`

## `sources/bpf-next/fs/smb/client/dfs.c`
- Purpose: DFS-aware mount and tree-connect orchestration. It resolves referrals, walks nested/interlink referrals, updates mount context for target shares, and provides a DFS-aware `cifs_tree_connect()`.
- Important symbols: `dfs_parse_target_referral()` maps a referral target into `smb3_fs_context`; `dfs_referral_walk()` / `__dfs_referral_walk()` perform iterative referral chasing using `dfs_ref_walk`; `dfs_mount_share()` decides DFS vs non-DFS mount flow; `tree_connect_dfs_target()` retries tree connect across cached targets.
- Dependencies: consumes `dfs.h` walk helpers, `dfs_cache_*` lookup/target iteration, `dns_resolve_unc()`, and mount/session helpers from `connect.c`. It also depends on `server->leaf_fullpath` and `ctx->dfs_root_ses` conventions established elsewhere.
- Integration role: this is the DFS policy layer between generic mount/session logic and cached referral data. It converts referral results into new session/tcon attempts and updates superblock prepath handling for DFS links and failover.
- Risks: referral walking mutates `mnt_ctx` connections repeatedly via `cifs_mount_put_conns()` and reacquisition, so ownership/lifetime mistakes would be expensive. Interlink handling depends on precise `-EREMOTE` propagation. Tree reconnect correctness depends on cached target host matching, not just share string matching.
- Study notes: read together with `dfs.h` and `dfs_cache.c`. The most important state handoff is `ctx->dfs_root_ses`, which preserves an IPC-capable root session for further referral requests even as the active target session changes.
