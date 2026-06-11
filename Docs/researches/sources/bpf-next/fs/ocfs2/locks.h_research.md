# Research: sources/bpf-next/fs/ocfs2/locks.h

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/locks.h`
- Purpose: declarations for OCFS2 flock and POSIX lock hooks.
- Important symbols/config: exposes `ocfs2_flock()` and `ocfs2_lock()`.
- Dependencies/integration: consumed by file operation tables.
- Risks/study notes: behavior complexity is entirely in `locks.c`.
