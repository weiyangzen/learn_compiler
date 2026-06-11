# Research: sources/bpf-next/fs/xfs/scrub/findparent.h

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/findparent.h`
- Purpose: public interface for parent-finding scans and confirmation helpers.
- Important symbols: `struct xrep_parent_scan_info` packages scrub context, `xchk_iscan`, dirent hook, mutex-protected `parent_ino`, and `lookup_parent`; `xrep_findparent_scan_found` is the synchronization point for live updates.
- Dependencies/integration: consumed by `findparent.c` and likely repair code needing a long-running live scan plus notifier hook.
- Risks/study notes: `parent_ino` updates are mutex protected, but callers still need the surrounding inode lock protocol described in the implementation comments to read/use results safely.
