# Research: sources/bpf-next/include/asm-generic/audit_signal.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/audit_signal.h`
- Purpose: syscall-number fragment for audit signal operations.
- Important symbols: `__NR_kill`, `__NR_tgkill`, `__NR_tkill`.
- Dependencies/integration: inclusion fragment only.
- Risks/study notes: lacks include guards/comment banner because it is meant to be embedded in a list context.
