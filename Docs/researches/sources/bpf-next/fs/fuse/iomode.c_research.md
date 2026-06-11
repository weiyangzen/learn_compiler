# Research: sources/bpf-next/fs/fuse/iomode.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/fuse/iomode.c`
- Purpose: manages per-inode/per-open FUSE I/O modes so cached I/O, uncached direct I/O, and passthrough-backed access do not conflict.
- Important symbols/config: `fuse_file_io_open`, `fuse_file_io_release`, `fuse_file_cached_io_open`, `fuse_inode_uncached_io_start/end`, `fuse_file_passthrough_open`; `fi->iocachectr` is the state counter (`>0` cached refs, `<0` uncached refs), `FUSE_I_CACHE_IO_MODE` is the inode-state bit, `FOPEN_PASSTHROUGH_MASK` constrains server flags.
- Dependencies/integration: uses `fuse_inode_backing*` and `fuse_backing_put` to coordinate with passthrough mode; called from open/release paths and mmap-first-use paths; disabled for DAX or servers without `open`.
- Risks: concurrency correctness depends on `fi->lock`, waitqueue wakeups, and the sign/transition rules of `iocachectr`. Server flag mismatches are normalized to user-visible `-EIO`, which treats bad server open mode combinations as protocol errors.
- Study notes: cached mode waits for outstanding uncached writers to drain; uncached mode refuses when cache refs exist; passthrough is just a special uncached mode with a backing file attached.
