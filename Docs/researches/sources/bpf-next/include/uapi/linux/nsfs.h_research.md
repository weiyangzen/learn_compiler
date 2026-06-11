# Research: sources/bpf-next/include/uapi/linux/nsfs.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/nsfs.h`
Purpose: namespace filesystem ioctl ABI for interrogating namespace objects and mount-namespace metadata. Important pieces are the `NS_GET_*`/`NS_MNT_GET_*` ioctls, versioned structs `mnt_ns_info`, `nsfs_file_handle`, `ns_id_req`, and stable namespace identity enums (`init_ns_ino`, `init_ns_id`, `ns_type`); dependencies are `<linux/ioctl.h>` and `<linux/types.h>`. Risks/study: several structs carry explicit size/version constants for forward compatibility, some enum members are kernel-only, and callers must treat `ns_type` bit values as ABI-coupled to `CLONE_NEW*` semantics.
