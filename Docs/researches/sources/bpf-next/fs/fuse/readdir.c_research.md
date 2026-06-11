# Research: sources/bpf-next/fs/fuse/readdir.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/fuse/readdir.c`
- Purpose: implements cached and uncached `readdir`/`readdirplus`, directory-entry cache population in pagecache, dentry/inode linking for `readdirplus`, and cache invalidation/versioning.
- Important symbols/config: `fuse_readdir`, `fuse_readdir_uncached`, `fuse_readdir_cached`, `parse_dirfile`, `parse_dirplusfile`, `fuse_direntplus_link`, `fuse_add_dirent_to_cache`, `fuse_rdc_reset`; `FOPEN_CACHE_DIR`, `fc->do_readdirplus`, `fc->readdirplus_auto`, `FUSE_I_ADVISE_RDPLUS`, `FUSE_I_INIT_RDPLUS`.
- Dependencies/integration: uses FUSE read request builders, inode locking, dcache lookup/allocation (`d_lookup`, `d_alloc_parallel`, `d_splice_alias`), inode attribute refresh (`fuse_change_attributes`), ACL cache invalidation, and pagecache primitives for directory-cache pages.
- Risks: parser rejects malformed names, lengths, or slashes with `-EIO`; cache coherence relies on mtime plus iversion checks and `fi->rdc.version`. `readdirplus` must issue `FORGET` if it parsed but failed to link an entry.
- Study notes: cached mode is opportunistic and falls back to uncached if the requested position is not present; uncached mode may still populate the cache when `FOPEN_CACHE_DIR` is set.
