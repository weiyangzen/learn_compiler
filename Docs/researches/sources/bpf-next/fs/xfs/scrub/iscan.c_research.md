# Research: sources/bpf-next/fs/xfs/scrub/iscan.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/iscan.c`
- Purpose: live inode scanner that walks all allocated inodes while remaining correct under concurrent inode creation/deletion by combining AGI-held cursor advancement with live-update predicates.
- Important symbols: scan cursor machinery `xchk_iscan_find_next`, `xchk_iscan_move_cursor`, `xchk_iscan_advance`, batch iget path `xchk_iscan_iget`, batch bookkeeping `__batch_ino` / `__skipped_inomask`, public iteration API `xchk_iscan_iter`, and live-update selector `xchk_iscan_want_live_update`.
- Dependencies/integration: depends on inobt lookups under AGI, passive perag references, killable waits, inodegc flush/push, and caller-provided live-update hooks. `skip_ino` support lets callers suppress a specific inode from scans.
- Risks/study notes: correctness depends on callers marking visited inodes only after taking exclusive-enough locks. `-EAGAIN`, `-EBUSY`, and `-ECANCELED` have distinct meanings. The wraparound math around `scan_start_ino` / `__visited_ino` is central to deciding whether hooks must replay updates.
