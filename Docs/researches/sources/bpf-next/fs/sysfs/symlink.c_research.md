# Research: sources/bpf-next/fs/sysfs/symlink.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/sysfs/symlink.c`
- Purpose: sysfs symlink create/remove/rename helpers.
- Important symbols: `sysfs_do_create_link_sd()` safely snapshots `target_kobj->sd` under `sysfs_symlink_target_lock` and creates a kernfs link; `sysfs_delete_link()` removes a tagged symlink using target namespace; `sysfs_rename_link_ns()` validates link type and target before rename.
- Dependencies: kernfs links, kobjects, security-sensitive lifetime synchronization via `sysfs_symlink_target_lock`.
- Integration role: provides both root-level and object-local symlink operations for driver core and subsystems.
- Risks: target kobjects are not owned by the caller; the lock only protects dereference of `sd`, not broader object semantics. Namespace-aware deletion/rename must match the target namespace.
- Study notes: compare `sysfs_remove_link()` (name-only removal) with `sysfs_delete_link()` (target-aware removal in tagged dirs).
