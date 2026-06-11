# Research: sources/bpf-next/block/partitions/mac.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/partitions/mac.c`
Apple partition-map parser: it validates the driver descriptor, enforces a power-of-two block size, reads the partition map entries, and emits partitions while tagging `Linux_RAID` entries with `ADDPART_FLAG_RAID`. Under `CONFIG_PPC_PMAC` it also scores bootable partitions for PowerMac boot heuristics via `note_bootable_part()`; risks are unusual sector/block alignment cases, reliance on map-count sanity, and platform-specific boot scoring logic mixed into generic parsing.
