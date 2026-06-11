# Research: sources/bpf-next/fs/isofs/namei.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/namei.c`
Purpose: directory lookup by scanning ISO directory entries and applying naming policy. Important symbols: `isofs_cmp()`, `isofs_find_entry()`, `isofs_lookup()`. Dependencies/integration: reuses Rock Ridge, Joliet, Acorn, or ISO name translation paths; uses `isofs_iget()` to materialize found inodes and `d_splice_alias()` to integrate with dcache. Risks/study notes: linear scan with manual split-entry reconstruction; hidden/associated entry filtering affects lookup visibility just like readdir; corrupted entry lengths are treated as hard failures.
