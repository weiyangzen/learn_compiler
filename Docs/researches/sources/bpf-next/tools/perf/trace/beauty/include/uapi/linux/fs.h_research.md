# Research: sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/fs.h

Source group: `group-004542-5cd9263853a9`
Grouped report: `Docs/researches/groups/group-004542-5cd9263853a9_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/fs.h`
- Purpose: broad filesystem UAPI header covering generic FS/block ioctls, inode/file attribute structs and flags, dedupe/clone/trim structs, read/write flags, pagemap and procmap ioctl ABIs, and miscellaneous filesystem constants.
- Important symbols/configuration: `struct fsxattr` and `struct file_attr` for inode attributes; `FS_XFLAG_*` and `FS_*_FL` flag sets; block-device ioctls `BLK*`; cloning/dedupe ioctls `FICLONE`, `FIDEDUPERANGE`; per-IO flags `RWF_*`; procfs query ioctls `PAGEMAP_SCAN`/`PROCMAP_QUERY` and their structs.
- Dependencies: includes `linux/limits.h`, `linux/ioctl.h`, `linux/types.h`, optionally `linux/fscrypt.h`, and `linux/mount.h` outside kernel builds.
- Integration role: central header for syscall/ioctl decoders and userspace tools touching generic file, block, procfs, and pagemap/query interfaces; in this repo subset it is a source of stable symbolic names for perf trace beautification.
- Risks: this file mixes old fixed-layout ioctls with newer size-versioned structs (`file_attr`, `pm_scan_arg`, `procmap_query`), so consumers must respect struct sizes, reserved-zero fields, flexible arrays, and context-specific semantics of flags. Some macros alias identical values for different subsystems.
- Study notes: useful conceptual buckets are block ioctls, inode attribute APIs, dedupe/clone APIs, `preadv2/pwritev2` flags, and the newer procfs query ABIs; the comments clearly identify which structs are versioned and extensible.
