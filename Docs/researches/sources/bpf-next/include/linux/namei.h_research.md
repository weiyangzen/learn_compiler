# Research: sources/bpf-next/include/linux/namei.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/namei.h`
- Purpose: core VFS pathname lookup and dentry-operation API surface.
- Important symbols: lookup flags (`LOOKUP_*`), `MAXSYMLINKS`, `MAX_NESTED_LINKS`, path helpers like `user_path_at()`, `kern_path()`, `vfs_path_lookup()`, creation/removal helpers, rename helpers, `mode_strip_umask()`, `retry_estale()`.
- Dependencies/integration: sits at the boundary of VFS pathwalk, dentry locking, mount traversal, namespace scoping, and ACL/umask behavior.
- Risks/study notes: flags combine pathwalk mode, final-component intent, and security scoping; misuse can change symlink, mount, or creation semantics materially. The start/end helper pairs imply strict lock/lifetime discipline around dentries and rename state.
