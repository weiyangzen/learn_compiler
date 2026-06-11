# Research: sources/bpf-next/include/asm-generic/audit_write.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/audit_write.h`
- Purpose: top-level audit “write” syscall fragment, including directory-write cases plus additional mutating syscalls.
- Important symbols: includes `audit_dir_write.h`, then adds `acct`, `swapon`, `quotactl`, truncate/fallocate, and optionally `bind`.
- Dependencies/integration: same list-fragment pattern as other audit headers.
- Risks/study notes: `bind` is included with a comment acknowledging only limited filesystem effect, so audit categories are policy-driven rather than purely object-type-driven.
