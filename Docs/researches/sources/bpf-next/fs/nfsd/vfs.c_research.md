# Research: sources/bpf-next/fs/nfsd/vfs.c

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nfsd/vfs.c`
Purpose: main NFSD VFS adapter layer. It translates NFS RPC semantics into Linux VFS operations for lookup, setattr, open/read/write/commit, create/link/rename/unlink, readdir, statfs, xattrs, and some NFSv4.2 helpers like clone/copy/fallocate.

Important symbols/configuration: global tunables `nfsd_disable_splice_read`, `nfsd_io_cache_read`, `nfsd_io_cache_write`; error mapper `nfserrno`; mount/export traversal helpers `nfsd_cross_mnt`, `nfsd_lookup_parent`, `nfsd_mountpoint`; setattr pipeline `nfsd_sanitize_attrs`, `nfsd_get_write_access`, `__nfsd_setattr`, `nfsd_setattr`; I/O paths `nfsd_splice_read`, `nfsd_iter_read`, `nfsd_direct_read`, `nfsd_vfs_write`, `nfsd_commit`; namespace/object mutation entrypoints `nfsd_create`, `nfsd_symlink`, `nfsd_link`, `nfsd_rename`, `nfsd_unlink`; permission gate `nfsd_permission`. `CONFIG_NFSD_V4` gates junction detection, clone/fallocate, xattr helpers, and some access-mode bits.

Dependencies/integration: depends heavily on export and filehandle helpers (`fh_verify`, `fh_compose`, `fh_fill_pre_attrs`, `fh_fill_post_attrs`, `fh_want_write`), filecache (`nfsd_file_acquire_gc`, `nfsd_file_put`, cached-file close checks), RPC request context (`svc_rqst`), and tracepoints from `trace.h`. The NFSv4 pieces interact with compound state and sessions via `xdr4.h` structures and `nfsd4_get_cstate`.

Risks: a large amount of behavior is semantic translation, not raw VFS passthrough. Subtle points include mount-crossing rules (`V4ROOT`, `NOHIDE`, namespace-relative mountpoints), delegation retries on `-EAGAIN`, write verifier resets on storage failures, direct-I/O alignment handling, and owner-override permission behavior. Locking and lifetime are delicate: several paths intentionally hold inode or parent-directory locks across pre/post attr collection, or defer closes/retries to avoid rename/unlink conflicts with cached open files. Error conversion is protocol-visible, so `-EBUSY`, `-EOPENSTALE`, `-EINVAL`, xattr-specific codes, and `-EAGAIN` retries matter.

Study notes: read it in clusters: path traversal, setattr, read/write fast paths, namespace mutations, readdir, xattrs, permission. The trace calls at function entry/exit make it easy to map control flow. The read/write code is performance-tuned and worth studying separately from the metadata operations.
