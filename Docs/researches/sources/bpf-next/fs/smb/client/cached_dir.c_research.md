# Research: sources/bpf-next/fs/smb/client/cached_dir.c

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/cached_dir.c`
- Purpose: directory-handle cache for SMB2/SMB3 directory opens, including lease-backed reuse, lazy cleanup, and invalidation on reconnect or lease break.
- Important symbols/configuration: `open_cached_dir()` is the main acquisition path and can compound `SMB2_open` with `SMB2_query_info`; `find_or_create_cached_dir()` manages the cache list and construction races; `cached_dir_lease_break()` invalidates an entry on lease break; `invalidate_all_cached_dirs()` and `free_cached_dirs()` tear down caches during reconnect/unmount; the laundromat worker ages out entries using `dir_cache_timeout`.
- Dependencies: many CIFS internals (`cifs_pick_channel`, path conversion, SMB2 create/query helpers, lease parsing, reconnect replay helpers, workqueues, tcon refs). Structure definitions live in `cached_dir.h`.
- Integration role: performance layer above normal directory opens, letting later lookups/readdir logic reuse durable leased handles and cached metadata.
- Risks: concurrency is intricate. Validity depends on both `time` and `has_lease`; `close_cached_dir_locked()` assumes refcount invariants; some cleanup paths steal a “lease reference” instead of doing a normal put; dentry lifetime is split across multiple workqueues. Misordering here would produce use-after-free or leaked server opens.
- Study notes: cached entries are indexed both by path and sometimes matched by `dentry`; parent cached-dir lease keys can be propagated into child opens; failure paths remove partially constructed entries from the list before final close.
