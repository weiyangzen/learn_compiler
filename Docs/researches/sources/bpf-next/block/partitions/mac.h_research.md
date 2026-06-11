# Research: sources/bpf-next/block/partitions/mac.h

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/partitions/mac.h`
Mac partition-map layout header containing the on-disk structures and constants (`MAC_PARTITION_MAGIC`, `MAC_DRIVER_MAGIC`, `MAC_STATUS_BOOTABLE`, `APPLE_AUX_TYPE`) used by `mac.c`. Its integration role is purely declarative, but it is ABI-relevant because field sizes/order must match the on-disk format exactly; study it alongside the sector/block offset math in `mac.c`.
