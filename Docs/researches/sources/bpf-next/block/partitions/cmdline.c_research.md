# Research: sources/bpf-next/block/partitions/cmdline.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/cmdline.c`
- Purpose: implements `blkdevparts=` command-line partition parsing for fixed-layout block devices.
- Important symbols: `struct cmdline_subpart`, `struct cmdline_parts`, parsing helpers, `cmdline_partition()`, `cmdline_parts_verifier()`, `__setup("blkdevparts=", ...)`.
- Configuration/behavior: enabled by `CONFIG_CMDLINE_PARTITION`; supports size, optional `@offset`, name `(name)`, and `ro`/`lk` suffixes; uses `PAGE_SIZE` as a minimum partition-size sanity threshold.
- Dependencies: kernel command-line setup hooks, `memparse`, generic partition helpers, partition metadata (`volname`, readonly flags).
- Integration role: parser runs early in the probe list and can override on-disk partitioning for matching disk names.
- Risks/study notes: parsed definitions are global and reused across devices by name match; overlap detection is only advisory via warnings; power-up lock flag is parsed but not applied into `state->parts[]` in this file.
