# Research: sources/bpf-next/security/landlock/tsync.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/tsync.h`
Purpose: declaration for TSYNC helper. Important symbols: `landlock_restrict_sibling_threads()`. Dependencies: `linux/cred.h`. Integration role: used only by `syscalls.c` to propagate a prepared cred to sibling threads. Risks/study notes: no local policy logic.
