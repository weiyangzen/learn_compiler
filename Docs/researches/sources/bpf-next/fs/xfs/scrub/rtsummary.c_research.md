# Research: sources/bpf-next/fs/xfs/scrub/rtsummary.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtsummary.c`
Purpose: scrub the realtime summary file by recomputing its counters from the rtbitmap into an `xfile` and byte-comparing that synthetic version against the on-disk summary inode. Important flow is `xchk_setup_rtsummary` -> `xchk_rtsum_compute` -> `xchk_rtsum_compare`, with word I/O helpers `xfsum_load/store/copyout` and accumulation callback `xchk_rtsum_record_free`; risks/study notes: summary correctness is downstream of rtbitmap correctness, geometry checks are front-loaded under rtgroup lock, and all summary-file mappings must be written extents before comparison.
