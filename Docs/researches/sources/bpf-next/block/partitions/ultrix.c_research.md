# Research: sources/bpf-next/block/partitions/ultrix.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/partitions/ultrix.c`
Ultrix parser that reads a disklabel placed at the end of the 16 KiB bootstrap area, checks `PT_MAGIC` and `PT_VALID`, and creates up to eight partitions from `pt_part[]`. It is small and legacy-specific; risks are native-endian struct interpretation and the absence of partition-count or `state->limit` validation.
