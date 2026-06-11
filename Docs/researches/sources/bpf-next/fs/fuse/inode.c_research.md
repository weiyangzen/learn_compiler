# Research: sources/bpf-next/fs/fuse/inode.c

Source group: `group-003586-3d68c729cfc2`
Grouped report: `Docs/researches/groups/group-003586-3d68c729cfc2_research.md`

## `sources/bpf-next/fs/fuse/inode.c`
- Purpose: connection, mount, superblock, inode allocation/eviction, FUSE_INIT negotiation, exportfs support, mount option parsing, syncfs/statfs, submount creation, and module init/teardown.
- Important symbols/config:
  - Global/module state: `fuse_conn_list`, `fuse_mutex`, `fuse_dev_waitq`, `fuse_max_pages_limit`, `fuse_default_req_timeout`, `fuse_max_req_timeout`, `max_user_bgreq`, `max_user_congthresh`.
  - Mount/config objects: `struct fuse_fs_context`, `fuse_fs_parameters[]`, `fuse_context_ops`, `fuse_fs_type`/`fuseblk_fs_type`.
  - Lifecycle hooks: `fuse_conn_init()`, `fuse_conn_put()`, `fuse_fill_super_common()`, `fuse_send_init()`, `fuse_conn_destroy()`, `fuse_mount_destroy()`.
  - Attr/inode core: `fuse_change_attributes_common()`, `fuse_change_attributes()`, `fuse_iget()`, `fuse_ilookup()`.
- Dependencies:
  - Includes `fuse_i.h`, `fuse_dev_i.h`, and `dev_uring_i.h`; ties together VFS, device transport, control fs, DAX, passthrough, timeout worker, and directory/file code.
  - Uses exportfs callbacks, fs_context parsing, BDI setup, and module/sysfs registration APIs from the kernel core.
- Integration role:
  - `process_init_reply()` is the main feature-negotiation point: it translates FUSE protocol flags into `fuse_conn` behavior bits used throughout `dir.c` and `file.c`.
  - `fuse_fill_super_common()` builds the superblock and root inode, installs dentry ops, BDI, namespace/mount policy, and registers the connection globally/control-fs-wise.
  - `fuse_iget()` handles inode lookup/creation, including special-case submount roots and stale-nodeid reuse handling.
  - `fuse_change_attributes_common()` is the shared attr-cache update engine, including writeback-cache masking and birthtime cache handling.
  - `fuse_sync_fs_writes()` and `fuse_sync_fs()` coordinate syncfs with outstanding writeback using `fuse_sync_bucket`.
- Risks:
  - `FUSE_INIT` negotiation is dense and highly version/flag dependent; a bad assumption here changes semantics across the whole subsystem.
  - Inode reuse/staleness handling is subtle: `evict_ctr`, `attr_version`, bad-inode marking, and submount lookup refs all exist to avoid stale identity/caching bugs.
  - Mount security and namespace restrictions are enforced here (`fd` must be a fuse device, same userns, idmapping preconditions), so regressions are high impact.
- Study notes:
  - Start with `fuse_conn_init()` -> `fuse_fill_super_common()` -> `fuse_send_init()` -> `process_init_reply()` to understand system bring-up.
  - Then read `fuse_iget()` and `fuse_change_attributes_common()`; those two explain most cache and identity behavior observed elsewhere.
  - The file also defines the module’s global initialization path (`fuse_init()`/`fuse_exit()`), so it is the best place to anchor subsystem-level understanding.
