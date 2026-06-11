# Research: sources/bpf-next/fs/smb/server/glob.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/glob.h`
- Purpose: ksmbd-local global macros for debug logging, Unicode sizing, and default allocation flags.
- Important symbols: debug bitmask constants, `ksmbd_debug()`, `UNICODE_LEN(x)`, `KSMBD_DEFAULT_GFP`, `pr_fmt`.
- Dependencies: includes server-local `unicode.h` and `vfs_cache.h`; depends on global `ksmbd_debug_types`.
- Integration role: common utility header used throughout the server for logging and memory-allocation policy.
- Risks: `KSMBD_DEFAULT_GFP` includes `__GFP_RETRY_MAYFAIL`, which is a deliberate allocation policy choice with latency implications. `ksmbd_debug()` compiles to `pr_info`, so noisy debug categories can flood logs.
- Study notes: `pr_fmt` is optionally prefixed with `SUBMOD_NAME`, giving per-submodule log tagging when a source defines it.
