# Research: sources/bpf-next/fs/kernfs/symlink.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/kernfs/symlink.c`
- Purpose: creation and path-resolution logic for kernfs symlink nodes.
- Important symbols: `kernfs_create_link()` allocates a `KERNFS_LINK` node pointing at `target_kn`; `kernfs_get_target_path()` computes a relative symlink string from parent to target; `kernfs_iop_get_link()` allocates the resolved path and registers `kfree_link` as delayed cleanup; `kernfs_symlink_iops` wires VFS methods.
- Dependencies/configuration: uses `kernfs_new_node()`, `kernfs_add_one()`, `kernfs_parent()`, `kernfs_rcu_name()`, and root `kernfs_rwsem`; ownership is copied from `target->iattr` when present.
- Integration role: symlinks are lightweight `kernfs_node`s whose actual target string is generated on demand from node topology instead of stored as a fixed path.
- Risks: relative-path generation walks both parent and target ancestry and must honor `PATH_MAX`; correctness depends on holding `kernfs_rwsem` while traversing names and parents.
- Study notes: useful example of kernfs storing relationships as node references rather than materialized strings.
