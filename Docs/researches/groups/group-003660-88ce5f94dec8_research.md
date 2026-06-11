## `sources/bpf-next/fs/smb/client/connect.c`
- Purpose: core CIFS/SMB connection lifecycle code for TCP/RDMA transport, demultiplexing inbound PDUs, reconnect handling, session/tcon matching/reuse, mount-time session/tcon acquisition, and teardown.
- Important symbols: `cifs_reconnect()`/`__cifs_reconnect()` drive reconnect state transitions (`CifsNeedReconnect`, `CifsNeedNegotiate`); `cifs_demultiplex_thread()` is the receive loop; `cifs_get_tcp_session()`, `cifs_get_smb_ses()`, `cifs_get_tcon()` implement layered reuse/allocation; `cifs_sb_tlink()` and the `tlink_tree` manage multiuser per-UID tcon links; `cifs_mount*()` coordinates mount setup.
- Configuration and feature gates: heavy `#ifdef` branching for DFS (`CONFIG_CIFS_DFS_UPCALL`), witness/SWN, SMB Direct/RDMA (`CONFIG_CIFS_SMB_DIRECT`), keyring creds (`CONFIG_KEYS`), legacy Unix extensions, and lockdep socket reclassification. Timeouts like `TLINK_IDLE_EXPIRE`, `MAX_STATUS_IO_TIMEOUT`, echo intervals, and credit limits materially affect behavior.
- Dependencies: relies on `server->ops` and `server->vals` for dialect-specific behavior, `dns_resolve_*` for host resolution, DFS cache/walk helpers, SWN/witness helpers, RDMA helpers, NLS/fs context structures, and CIFS global session/tcon lists protected by `cifs_tcp_ses_lock` plus per-object spinlocks/mutexes.
- Integration role: this file is the hub joining transport state, SMB session state, tree connects, mount context parsing, DFS failover, multichannel follow-up work, and superblock/tlink lifetime rules. Other files feed it paths (`dir.c`), DFS referral decisions (`dfs*.c`), and hostname resolution (`dns_resolve.c`).
- Risks: concurrency is the main hazard here. The code mixes global locks, per-server/session/tcon locks, delayed work, kthreads, wait queues, and refcounts; wrong ordering would cause deadlocks or UAFs. Reconnect paths also mutate shared state while pending MIDs are moved/callbacked. DFS reconnect can swap hostname/IP mid-flight. Negative-session-response handling over RFC1001 is subtle and easy to regress.
- Study notes: trace the layering in order: `cifs_get_tcp_session` -> `cifs_get_smb_ses` -> `cifs_get_tcon` -> `mount_setup_tlink`; then study receive/reconnect path: `cifs_demultiplex_thread` -> `is_smb_response`/`standard_receive3` -> `handle_mid`; then follow teardown: `cifs_put_tcon` -> `__cifs_put_smb_ses` -> `cifs_put_tcp_session` -> `clean_demultiplex_info`.

## `sources/bpf-next/fs/smb/client/dfs.c`
- Purpose: DFS-aware mount and tree-connect orchestration. It resolves referrals, walks nested/interlink referrals, updates mount context for target shares, and provides a DFS-aware `cifs_tree_connect()`.
- Important symbols: `dfs_parse_target_referral()` maps a referral target into `smb3_fs_context`; `dfs_referral_walk()` / `__dfs_referral_walk()` perform iterative referral chasing using `dfs_ref_walk`; `dfs_mount_share()` decides DFS vs non-DFS mount flow; `tree_connect_dfs_target()` retries tree connect across cached targets.
- Dependencies: consumes `dfs.h` walk helpers, `dfs_cache_*` lookup/target iteration, `dns_resolve_unc()`, and mount/session helpers from `connect.c`. It also depends on `server->leaf_fullpath` and `ctx->dfs_root_ses` conventions established elsewhere.
- Integration role: this is the DFS policy layer between generic mount/session logic and cached referral data. It converts referral results into new session/tcon attempts and updates superblock prepath handling for DFS links and failover.
- Risks: referral walking mutates `mnt_ctx` connections repeatedly via `cifs_mount_put_conns()` and reacquisition, so ownership/lifetime mistakes would be expensive. Interlink handling depends on precise `-EREMOTE` propagation. Tree reconnect correctness depends on cached target host matching, not just share string matching.
- Study notes: read together with `dfs.h` and `dfs_cache.c`. The most important state handoff is `ctx->dfs_root_ses`, which preserves an IPC-capable root session for further referral requests even as the active target session changes.

## `sources/bpf-next/fs/smb/client/dfs.h`
- Purpose: local DFS mount/referral-walk definitions and helpers.
- Important symbols: `DFS_INTERLINK()` classifies referral server/storage flags; `struct dfs_ref` stores one referral level’s canonical path, full path, root session, target list, and current iterator; `struct dfs_ref_walk` is a fixed-depth stack over `MAX_NESTED_LINKS`.
- Dependencies: depends on CIFS mount/session/tcon types, DFS cache target-list API, path canonicalization helpers, and NLS/remap support.
- Integration role: provides the lightweight state machine API used by `dfs.c` to walk referrals without embedding stack manipulation logic there. Helpers like `ref_walk_next_tgt()`, `ref_walk_get_tgt()`, `ref_walk_set_tcon()`, and `dfs_get_referral()` encode the expected DFS cache/refcount semantics.
- Risks: inline helpers own significant lifetime behavior. `__ref_walk_free()` conditionally puts `ref->ses`; `ref_walk_set_tcon()` transfers session ownership into `tcon->dfs_ses_list`; misuse would leak or double-put DFS root sessions.
- Study notes: `ref_walk_mark_end()` uses `ERR_PTR(-ENOENT)` as an end marker in `tit`; that sentinel convention is important for understanding loop termination in `dfs.c`.

## `sources/bpf-next/fs/smb/client/dfs_cache.c`
- Purpose: global DFS referral cache with lookup, refresh, target hint management, remount refresh, procfs inspection/flush, and background refresh work.
- Important symbols: `struct cache_entry` stores canonical path, TTL/expiry, referral metadata, target list, and preferred target hint; `dfs_cache_find()` is the main lookup-and-refresh API; `dfs_cache_noreq_find()` is read-only cache lookup; `cache_refresh_path()` is the core fetch/update path; `dfs_cache_refresh()` periodically refreshes DFS sessions and tcons.
- Configuration/data limits: fixed hash table size (`CACHE_HTABLE_SIZE`), max entries (`CACHE_MAX_ENTRIES`), and TTL floor/default (`CACHE_MIN_TTL`, `CACHE_DEFAULT_TTL`). `dfs_cache_ttl` is a global atomic reduced to the minimum active TTL.
- Dependencies: uses `ses->server->ops->get_dfs_refer` via IPC tcons, `dns_resolve_unc()` for share-address matching, path normalization through NLS conversion, workqueue `dfscache_wq`, and superblock/tcon helpers for remount and prefix updates.
- Integration role: this is the persistence and target-selection layer for DFS. `connect.c` uses it for reconnect target counts/hints, `dfs.c` uses it for referral walking and target iteration, and remount/refresh paths use it to decide whether to force reconnect.
- Risks: locking is centered on global `htable_rw_lock`; refresh deliberately drops the read lock before network I/O to avoid deadlock with reconnect paths, so correctness relies on rechecking after reacquiring the lock. Target-hint updates use `READ_ONCE`/`WRITE_ONCE` without stronger synchronization. Canonicalization correctness depends on charset conversion and case-folding behavior.
- Study notes: the cache key is a canonicalized DFS path, not raw UNC input. Also note the distinction between refreshing a referral entry and deciding whether a current mounted target still matches any refreshed targets; that latter decision is what triggers reconnect in `__refresh_tcon_referral()`.

## `sources/bpf-next/fs/smb/client/dfs_cache.h`
- Purpose: public DFS cache API and target-list iterator definitions.
- Important symbols: `struct dfs_cache_tgt_list`, `struct dfs_cache_tgt_iterator`, `DFS_CACHE_TGT_LIST()` convenience macro, and helpers for iterating/freeing targets (`dfs_cache_get_tgt_iterator`, `dfs_cache_get_next_tgt`, `dfs_cache_free_tgts`).
- Dependencies: exposes interfaces to callers in mount/reconnect/tree-connect code without revealing `cache_entry` internals.
- Integration role: this header is the contract that lets `connect.c`, `dfs.c`, and inline helpers in `dfs.h` consume cached referrals and target lists uniformly.
- Risks: ownership is manual. Returned iterators own duplicated strings and must be freed with `dfs_cache_free_tgts()`. Callers also rely on canonical-path preconditions for the `noreq_*` APIs.
- Study notes: the interface is split deliberately between request-capable lookup (`dfs_cache_find`) and no-network lookup/update (`dfs_cache_noreq_*`), which matters for reconnect paths that cannot safely block on new DFS queries.

## `sources/bpf-next/fs/smb/client/dir.c`
- Purpose: CIFS dentry/path/inode-facing operations, especially path construction, lookup, create/atomic open/tmpfile/mknod, and case-insensitive dentry behavior.
- Important symbols: `cifs_build_path_to_root()` and `build_path_from_dentry*()` construct share-relative or DFS-prefixed paths; `cifs_atomic_open()` and `__cifs_do_create()` are the main create/open path; `cifs_lookup()` drives inode lookup; `cifs_d_revalidate()` manages dentry freshness; `cifs_ci_hash()`/`cifs_ci_compare()` implement case-insensitive lookup.
- Dependencies: integrates with superblock flags (`CIFS_MOUNT_*`), tlink/tcon accessors from `connect.c`, cached directory support (`cached_dir.h`), server dialect ops (`open`, `set_file_info`, `make_node`, inode queries), and DFS share flags (`SMB_SHARE_IS_IN_DFS`).
- Integration role: this is where mount/session state becomes concrete path strings and VFS-visible dentries/inodes. It consumes tlinks for multiuser mounts and respects DFS/prefix-path rules established during mount.
- Risks: path assembly is delicate. Prefix path insertion, DFS tree-name prepending, delimiter remapping, and `PATH_MAX`/buffer placement all interact. Create/open has many fallback branches: POSIX open, normal open, cache-related access escalation, oplock/lease setup, and temp-file naming loops. Cached-dir negative-dentry shortcuts can become stale if invalidation is wrong.
- Study notes: compare `cifs_build_path_to_root()` with `build_path_from_dentry_optional_prefix()` to understand mount-time vs operation-time path generation. For open/create behavior, the key split is legacy POSIX extensions vs SMB2+ open semantics.

## `sources/bpf-next/fs/smb/client/dns_resolve.c`
- Purpose: hostname/UNC-to-socket-address resolution for CIFS, including optional domain-qualified NetBIOS-name expansion.
- Important symbols: `dns_resolve_name()` first tries literal IP parsing via `cifs_convert_address()`, then optionally builds `name.dom` when the input looks like a NetBIOS name, then falls back to `dns_query()` through `resolve_name()`.
- Dependencies: kernel DNS resolver (`dns_query`), current net namespace, CIFS helpers `cifs_convert_address()` and `cifs_netbios_name()`, plus debug logging.
- Integration role: used by generic reconnect, DFS target parsing, and DFS root auto-resolution to translate hostnames into `sockaddr` for connection/session setup.
- Risks: domain-qualified resolution is only attempted for names classified as NetBIOS names; otherwise resolution goes directly to the raw name. Error reporting is intentionally coarse (`-EHOSTUNREACH` on parse failure after DNS success).
- Study notes: `resolve_name()` treats a positive return from `cifs_convert_address()` as success and `0` as “unable to determine ip address”; callers assume `sockaddr` output is fully populated when zero is returned.

## `sources/bpf-next/fs/smb/client/dns_resolve.h`
- Purpose: public DNS resolution declarations plus UNC helper.
- Important symbols: `dns_resolve_name()` and inline `dns_resolve_unc()`, which extracts the hostname component from a UNC path and resolves it.
- Dependencies: CIFS string helpers (`extract_unc_hostname`) and address conversion consumers in the rest of the client.
- Integration role: small but central glue used by DFS parsing and reconnect logic to avoid duplicating UNC hostname extraction.
- Risks: `dns_resolve_unc()` only validates `strlen(unc) < 3` and non-empty extracted hostname; malformed-but-longer UNC forms are delegated to `extract_unc_hostname()` behavior.
- Study notes: callers pass `dom` opportunistically, often from DFS-root session domain state, so resolution behavior can differ between normal mounts and DFS-derived targets.

## `sources/bpf-next/fs/smb/client/export.c`
- Purpose: minimal NFS export support scaffolding for CIFS, guarded by `CONFIG_CIFS_NFSD_EXPORT`.
- Important symbols: `cifs_export_ops` only wires `generic_encode_ino32_fh` and a stub `cifs_get_parent()` that currently returns `-EACCES`.
- Dependencies: Linux exportfs interfaces and CIFS inode/debug headers.
- Integration role: this file declares intent to support exporting CIFS mounts via NFSD, but the visible implementation is incomplete and effectively nonfunctional without mandatory `fh_to_dentry` support.
- Risks: code comments explicitly note missing mandatory export operations and the reliance on stable server inode numbers (`serverino`). As shown, enabling the config does not provide a complete export implementation.
- Study notes: this file is mostly a placeholder; the comments are more informative than the code.
