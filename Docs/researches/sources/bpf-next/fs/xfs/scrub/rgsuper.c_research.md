# Research: sources/bpf-next/fs/xfs/scrub/rgsuper.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rgsuper.c`
Purpose: scrub and minimally repair the realtime-group superblock, which here means “group 0 only” plus cross-references rather than revalidating on-disk contents. Core flow is `xchk_setup_rgsuperblock` -> `xchk_rgsuperblock` -> `xchk_rgsuperblock_xref`, with repair reduced to `xrep_rgsuperblock` calling `xfs_log_sb`; study note: this file treats mount-time validation as authoritative and mainly ensures the rt superblock is marked as used and FS-owned in rmap metadata.
