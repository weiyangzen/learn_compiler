# Research: sources/bpf-next/tools/include/uapi/linux/mount.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/mount.h`
Purpose: mount API UAPI spanning legacy mount flags and newer fd-based mount APIs (`open_tree`, `move_mount`, `fsopen`, `fsconfig`, `fsmount`, `mount_setattr`, `statmount`, `listmount`). Important symbols include `MS_*`, `OPEN_TREE_*`, `MOVE_MOUNT_*`, `enum fsconfig_command`, `struct mount_attr`, `struct statmount`, `struct mnt_id_req`, and the `STATMOUNT_*` masks; dependency is `linux/types.h`. Integration role: this header bridges old `mount(2)` flag space with the modern mount-fd and mount-introspection ABIs. Risks/study notes: the surface mixes old and new APIs, many structs are explicitly size-versioned for extensibility, and string-return offsets in `statmount` require careful buffer management.
