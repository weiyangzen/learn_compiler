# Research: sources/bpf-next/include/asm-generic/audit_change_attr.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/audit_change_attr.h`
- Purpose: syscall-number fragment used to classify “change attribute” operations for audit.
- Important symbols: conditional `__NR_*` entries for chmod/chown/xattr/link-related syscalls.
- Dependencies/integration: intended for inclusion into larger syscall tables; depends on architecture syscall number macros being defined.
- Risks/study notes: this is preprocessor data, so correctness is inclusion context and syscall coverage, not runtime behavior.
