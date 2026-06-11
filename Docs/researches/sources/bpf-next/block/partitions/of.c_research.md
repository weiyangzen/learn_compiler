# Research: sources/bpf-next/block/partitions/of.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/partitions/of.c`
Open Firmware fixed-partition parser: it looks for a device-tree node compatible with `"fixed-partitions"`, validates each child `reg` property against address/size cell counts and 512-byte sector alignment, then adds partitions with optional read-only flags and labels. Dependencies are OF APIs and `check.h`; risks are all-or-nothing failure on the first invalid child, dependence on device-tree cell conventions, and name sourcing from `label`/`name` only.
