# Research: sources/bpf-next/fs/ocfs2/dlm/dlmdebug.h

Source group: `group-003641-b2288311bf4f`
Grouped report: `Docs/researches/groups/group-003641-b2288311bf4f_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmdebug.h`
- Purpose: declarations for debug helpers and `debugfs` lifecycle hooks, with no-op stubs when `CONFIG_DEBUG_FS` is disabled.
- Important symbols:
  - `struct debug_lockres` holds seq/debugfs iteration state for lock resource dumping.
  - Exported helpers: `dlm_print_one_mle()`, `dlm_debug_init()`, `dlm_create_debugfs_subroot()`, `dlm_destroy_debugfs_subroot()`, `dlm_create_debugfs_root()`, `dlm_destroy_debugfs_root()`.
- Dependencies/configuration: `CONFIG_DEBUG_FS` controls whether real functions or inline stubs are compiled.
- Integration role: allows core DLM code to call debug setup/teardown unconditionally without scattering ifdefs.
- Risks: low; the main concern is callers assuming debugfs side effects exist when the build uses stubbed versions.
- Study notes: this header is the compile-time boundary between core DLM logic and optional observability plumbing.
