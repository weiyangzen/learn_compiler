# Research: sources/bpf-next/block/partitions/check.h

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/check.h`
- Purpose: shared parser interface and state for all partition-table detectors.
- Important symbols: `struct parsed_partitions`, `Sector`, `read_part_sector()`, `put_dev_sector()`, `put_partition()`, forward declarations for every parser entry point.
- Dependencies: page cache, block layer types, `seq_buf`, and internal `blk.h` for partition flags/meta types.
- Integration role: this is the contract between `core.c` and each format-specific parser; parsers fill `state->parts[]` and append human-readable probe output into `pp_buf`.
- Risks/study notes: `put_partition()` only records entries when `n < limit`; metadata lives in `parts[n]` and must be set by parsers explicitly.
