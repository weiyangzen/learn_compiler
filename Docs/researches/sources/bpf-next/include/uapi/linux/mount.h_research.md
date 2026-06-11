# Research: sources/bpf-next/include/uapi/linux/mount.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mount.h`
- Purpose: Large mount-related UAPI surface covering legacy mount flags, new mount API commands, mount attribute setting, and newer `statmount`/`listmount` query structs.
- Important symbols/deps: Contains classic `MS_*`, `OPEN_TREE_*`, `MOVE_MOUNT_*`, `fsconfig_command`, `MOUNT_ATTR_*`, `struct mount_attr`, `struct statmount`, `struct mnt_id_req`, and many `STATMOUNT_*` masks.
- Integration/risk/study notes: This header spans multiple generations of mount API, so study interfaces by syscall family; `statmount` is especially ABI-sensitive due to string offsets into the trailing flexible `str[]` area and versioned structure sizes.
