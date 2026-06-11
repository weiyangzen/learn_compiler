# Research: sources/bpf-next/include/linux/msdos_partition.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/msdos_partition.h`
- Defines legacy MBR partition-table entry layout and selected partition type constants.
- Important symbols: `MSDOS_LABEL_MAGIC`, packed `struct msdos_partition`, and `enum msdos_sys_ind` including extended, Linux, RAID, BSD, Solaris, and DDO-related partition IDs.
- Integration role: partition parsers and block-layer code need the exact packed on-disk layout.
- Risks/study notes: structure packing and little-endian fields are ABI-critical. The enum is descriptive rather than exhaustive; callers should not assume all partition IDs are represented.
