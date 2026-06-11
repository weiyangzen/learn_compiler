# Research: sources/bpf-next/block/partitions/osf.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/partitions/osf.c`
OSF/1 disklabel parser that reads sector 0, interprets a label at byte offset 64, verifies both magic fields, and exposes up to `MAX_OSF_PARTITIONS` entries with nonzero `p_size`. It is intentionally simple; risks are minimal validation beyond the dual magic check and direct trust in the partition count/offsets from the label.
