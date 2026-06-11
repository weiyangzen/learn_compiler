# Research: sources/bpf-next/fs/smb/client/dir.c

Source group: `group-003660-88ce5f94dec8`
Grouped report: `Docs/researches/groups/group-003660-88ce5f94dec8_research.md`

## `sources/bpf-next/fs/smb/client/dir.c`
- Purpose: CIFS dentry/path/inode-facing operations, especially path construction, lookup, create/atomic open/tmpfile/mknod, and case-insensitive dentry behavior.
- Important symbols: `cifs_build_path_to_root()` and `build_path_from_dentry*()` construct share-relative or DFS-prefixed paths; `cifs_atomic_open()` and `__cifs_do_create()` are the main create/open path; `cifs_lookup()` drives inode lookup; `cifs_d_revalidate()` manages dentry freshness; `cifs_ci_hash()`/`cifs_ci_compare()` implement case-insensitive lookup.
- Dependencies: integrates with superblock flags (`CIFS_MOUNT_*`), tlink/tcon accessors from `connect.c`, cached directory support (`cached_dir.h`), server dialect ops (`open`, `set_file_info`, `make_node`, inode queries), and DFS share flags (`SMB_SHARE_IS_IN_DFS`).
- Integration role: this is where mount/session state becomes concrete path strings and VFS-visible dentries/inodes. It consumes tlinks for multiuser mounts and respects DFS/prefix-path rules established during mount.
- Risks: path assembly is delicate. Prefix path insertion, DFS tree-name prepending, delimiter remapping, and `PATH_MAX`/buffer placement all interact. Create/open has many fallback branches: POSIX open, normal open, cache-related access escalation, oplock/lease setup, and temp-file naming loops. Cached-dir negative-dentry shortcuts can become stale if invalidation is wrong.
- Study notes: compare `cifs_build_path_to_root()` with `build_path_from_dentry_optional_prefix()` to understand mount-time vs operation-time path generation. For open/create behavior, the key split is legacy POSIX extensions vs SMB2+ open semantics.
