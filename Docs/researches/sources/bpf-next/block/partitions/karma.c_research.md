# Research: sources/bpf-next/block/partitions/karma.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/partitions/karma.c`
Minimal Rio Karma parser: it reads sector 0 into a packed local `disklabel`, checks `KARMA_LABEL_MAGIC`, and exposes up to two partitions whose `p_fstype` is `0x4d` and whose size is nonzero. Integration is only through `read_part_sector()`/`put_partition()` from `check.h`; risks are narrow format assumptions, hardcoded two-entry handling, and no deeper sanity checks beyond magic/type/size.
