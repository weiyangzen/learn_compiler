# Research: sources/bpf-next/block/partitions/atari.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/atari.c`
- Purpose: parses Atari AHDI and optional ICD/Supra partition formats, including linked extended partitions.
- Important symbols: `VALID_PARTITION`, `OK_id()`, `atari_partition()`, use of `struct rootsector` and `struct partition_info` from `atari.h`.
- Dependencies: requires 512-byte logical block size; uses `read_part_sector()`, `put_partition()`, and `seq_buf`.
- Integration role: identifies Atari partitioning heuristically from primary entries, then emits primary, extended, and possibly ICD extra partitions.
- Risks/study notes: no strong magic exists, so validity is inferred from entry plausibility; extended partition walking trusts linked `XGM` records; ICD parsing is compiled in via local `#define ICD_PARTS`, not Kconfig.
