# Research: sources/bpf-next/include/asm-generic/audit_dir_write.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/audit_dir_write.h`
- Purpose: syscall-number fragment for directory write/namespace mutation audit classification.
- Important symbols: conditional entries for rename/mkdir/rmdir/creat/link/unlink/symlink/mknod and their `*at` variants.
- Dependencies/integration: included from audit syscall tables such as `audit_write.h`.
- Risks/study notes: because it is shared as a fragment, duplicate or missing entries would silently skew audit categorization.
