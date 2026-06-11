# Research: sources/bpf-next/include/linux/dcache.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/dcache.h`
- Purpose: core VFS dentry cache data structure and API header.
- Important symbols/config: `struct qstr`, `struct dentry`, `struct dentry_operations`, `enum dentry_flags`; reference helpers (`dget`, `dput`, `dget_parent`), lookup/manipulation APIs (`d_lookup`, `d_add`, `d_move`, `d_rehash`, `d_drop`), and many type/introspection helpers (`d_is_dir`, `d_is_symlink`, `d_real`, `d_inode`).
- Dependencies/integration: foundational to VFS path lookup and mount/overlay/filesystem integration. Uses RCU, seqlocks, hashed lists, lockref, fsnotify flags, and overlay/union hooks (`d_real`, `d_backing_inode`).
- Risks/study notes: heavily concurrency-sensitive; comments explicitly call out lock ordering and callback locking rules. Negative/positive state is subtle: `d_is_negative()` currently only checks miss type and contains a `TODO` about whiteouts, while `d_really_is_negative()` instead keys off `d_inode == NULL`. Filesystem code must choose the right helper depending on layering and whiteout semantics.
