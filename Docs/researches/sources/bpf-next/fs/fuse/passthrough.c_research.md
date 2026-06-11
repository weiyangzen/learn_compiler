# Research: sources/bpf-next/fs/fuse/passthrough.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/fuse/passthrough.c`
- Purpose: implements FUSE passthrough operations that forward read/write/splice/mmap to a backing file while preserving FUSE metadata/accounting hooks.
- Important symbols/config: `fuse_passthrough_{read_iter,write_iter,splice_read,splice_write,mmap,open,release}`, `fuse_file_accessed`, `fuse_passthrough_end_write`; per-call `struct backing_file_ctx` carries `cred`, atime callback, and write-completion callback.
- Dependencies/integration: wraps `backing_file_*` helpers, uses `ff->passthrough` and `ff->cred` set up by `fuse_passthrough_open`, and updates FUSE inode timestamps/size via `fuse_invalidate_atime` and `fuse_write_update_attr`.
- Risks: backing-file lifetime and credential pairing must stay balanced (`fput`, `put_cred`). Writes take the FUSE inode lock around backing writes; missing that would desynchronize inode state updates.
- Study notes: `fuse_passthrough_open` looks up a server-provided `backing_id`, clones an open file for the FUSE file, and returns the backing object so iomode code can pin inode-wide uncached state.
