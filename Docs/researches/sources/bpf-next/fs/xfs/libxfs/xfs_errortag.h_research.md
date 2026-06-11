# Research: sources/bpf-next/fs/xfs/libxfs/xfs_errortag.h

Source group: `group-003688-14b1133e6b90`
Grouped report: `Docs/researches/groups/group-003688-14b1133e6b90_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_errortag.h`
- Purpose: central registry of XFS error-injection tags and default trigger rates, designed for dual use as plain constants or as an X-macro table.
- Important symbols/configuration: `XFS_ERRTAG_*` defines consecutive numeric ids through `XFS_ERRTAG_MAX`; `XFS_RANDOM_DEFAULT` gives the default probability denominator; when `XFS_ERRTAG` is defined, `XFS_ERRTAGS` expands each tag into `(enum name, sysfs knob, default rate)` triplets.
- Dependencies: consumed by runtime error-injection code and `XFS_TEST_ERROR` users; this subset directly matters because `xfs_exchmaps.c` checks `XFS_ERRTAG_EXCHMAPS_FINISH_ONE`.
- Integration role: provides the stable namespace linking internal failure sites to debug/sysfs controls and test harnesses.
- Risks: numbering must remain consecutive because array sizing depends on `MAX`; comments note `DROP_WRITES` is retained only for rejecting stale user input, which is a compatibility edge case.
- Study notes: useful for tracing fault-injection coverage. The presence of directory and exchmaps-specific tags (`DA_LEAF_SPLIT`, `EXCHMAPS_FINISH_ONE`) shows where developers expect recovery-path testing.
