# Research: sources/bpf-next/fs/xfs/scrub/iscan.h

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/iscan.h`
- Purpose: exposes live inode scan state and API.
- Important symbols/config: `struct xchk_iscan` fields for scan start, current cursor, visited cursor, retry timing, batch inode cache, `XCHK_ISCAN_OPSTATE_ABORTED`, `XCHK_ISCAN_OPSTATE_TRYLOCK_AGI`, and helper setters/testers.
- Dependencies/integration: shared by parent-finding, inode-mode recovery, and any scrub/repair feature needing filesystem-wide inode scans with live updates.
- Risks/study notes: the header exposes internal-looking fields because implementation and hook users coordinate via shared state; misuse outside the intended protocol could break update coverage.
