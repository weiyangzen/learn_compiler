# Research: sources/bpf-next/include/uapi/mtd/nftl-user.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/mtd/nftl-user.h`
Defines packed on-media NFTL metadata: block control info, three UCI variants, media header, and sentinel constants such as `ERASE_MARK`, `SECTOR_*`, `FOLD_MARK_IN_PROGRESS`, and zone state markers. Like the INFTL header, it depends only on `<linux/types.h>` and is layout-sensitive because it mirrors flash OOB/header bytes exactly. Integration role is binary interpretation of old NFTL media formats; risks are strict packing, fixed magic values, and format fragility across endian or compiler differences.
