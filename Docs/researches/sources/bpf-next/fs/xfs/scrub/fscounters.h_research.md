# Research: sources/bpf-next/fs/xfs/scrub/fscounters.h

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/fscounters.h`
- Purpose: shared state container for filesystem counter scrub/repair.
- Important symbols: `struct xchk_fscounters` stores expected totals (`icount`, `ifree`, `fdblocks`, `frextents`), delayed rt reservations, legal inode-count bounds, and `frozen` state.
- Dependencies/integration: allocated into `sc->buf` by `xchk_setup_fscounters`, then reused by scrub and repair.
- Risks/study notes: the struct assumes a two-phase workflow: setup populates bounds/state, scrub computes expected counts, repair consumes them.
