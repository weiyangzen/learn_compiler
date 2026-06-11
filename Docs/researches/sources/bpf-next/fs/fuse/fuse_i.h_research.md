# Research: sources/bpf-next/fs/fuse/fuse_i.h

Source group: `group-003586-3d68c729cfc2`
Grouped report: `Docs/researches/groups/group-003586-3d68c729cfc2_research.md`

## `sources/bpf-next/fs/fuse/fuse_i.h`
- Purpose: main internal FUSE header. It defines the core in-memory model for connections, mounts, inodes, open files, requests, request args/pages, sync buckets, fs context, and most cross-file APIs.
- Important symbols/config:
  - Core state carriers: `struct fuse_conn`, `struct fuse_mount`, `struct fuse_inode`, `struct fuse_file`, `struct fuse_req`, `struct fuse_args`, `struct fuse_args_pages`, `struct fuse_io_priv`.
  - Key state bits: `FUSE_I_*` inode flags, request `enum fuse_req_flag`, `FUSE_NOWRITE`, `FUSE_DEFAULT_MAX_PAGES_PER_REQ`, `FUSE_TIMEOUT_TIMER_FREQ`.
  - Numerous negotiated/optimization flags live in `struct fuse_conn` as bitfields: `writeback_cache`, `parallel_dirops`, `async_dio`, `passthrough`, `init_security`, `allow_other`, `no_*` feature probes, etc.
- Dependencies:
  - Pulls in `linux/fuse.h` ABI definitions and Linux VFS/MM headers.
  - Declares cross-file entry points consumed by `dir.c`, `file.c`, and `inode.c`, plus other not-shown modules (`dax.c`, `ioctl.c`, `iomode.c`, xattr/acl code, passthrough code).
- Integration role:
  - Establishes the shared protocol-building format: `struct fuse_args` with up to 4 input args and 2 output args, page-backed transfers, async end callback, and flags like `in_pages`, `out_pages`, `out_argvar`, `abort_on_kill`.
  - Encodes inode/file lifetime and cache coordination state used across directory and regular-file paths.
  - Provides small but critical inline helpers: nodeid access, bad/stale checks, request wrappers, folio array allocation, bucket decrement, and mount/conn lookup.
- Risks:
  - `struct fuse_conn` is large and multi-owner; many fields are only conditionally meaningful based on negotiated protocol flags or Kconfig.
  - API misuse is easy because correctness often depends on comments rather than types: e.g. holding `fc->killsb`, `fi->lock`, or obeying background request semantics.
  - `struct fuse_args` size limits and `is_ext/ext_idx` usage matter for protocol marshaling; overfilling input slots would be a latent ABI bug.
- Study notes:
  - Treat this file as the map for the subsystem: understand `fuse_conn`, `fuse_inode`, `fuse_file`, and `fuse_req` first.
  - Many “simple” helpers are semantic boundaries, especially `fuse_simple_request()`, `fuse_change_attributes()`, `fuse_set_nowrite()`, and `fuse_allow_current_process()`.
