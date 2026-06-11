# Research: sources/bpf-next/fs/sysfs/mount.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/sysfs/mount.c`
- Purpose: sysfs filesystem registration, mount-context setup, namespace handling, and superblock teardown.
- Important symbols: `sysfs_init_fs_context()` allocates `kernfs_fs_context`, grabs current net namespace tag, may switch `fc->user_ns` to the netns userns, marks mount as `global`; `sysfs_get_tree()` delegates to `kernfs_get_tree()` and marks new supers `SB_I_USERNS_VISIBLE`; `sysfs_kill_sb()` drops the namespace tag after `kernfs_kill_sb()`.
- Dependencies: kernfs root/mount helpers, kobject namespace APIs, network namespaces, fs_context APIs, `FS_USERNS_MOUNT`.
- Integration role: sysfs is a kernfs-backed filesystem with per-netns tagging but global mount semantics at the VFS superblock selection layer.
- Risks: lifecycle of `ns_tag` is explicit and must balance `kobj_ns_grab_current()` / `kobj_ns_drop()`. Non-kernmount callers require `kobj_ns_current_may_mount()`.
- Study notes: this file explains why sysfs visibility is namespace-sensitive even though the filesystem type is global.
