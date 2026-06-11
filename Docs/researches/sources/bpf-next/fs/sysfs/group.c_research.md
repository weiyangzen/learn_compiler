# Research: sources/bpf-next/fs/sysfs/group.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/sysfs/group.c`
- Purpose: bulk creation, update, removal, merge, and ownership changes for attribute groups.
- Important symbols: `internal_create_group()` handles optional subgroup directory creation plus file population; `create_files()` applies visibility callbacks (`is_visible`, `is_visible_const`, `is_bin_visible`) and supports update-by-remove/readd; `sysfs_create_groups()/sysfs_update_groups()/sysfs_remove_groups()` are batch wrappers; `sysfs_group_change_owner()` propagates UID/GID changes through group entries.
- Dependencies: kernfs lookups/removals, sysfs file creation helpers, `attribute_group` callbacks, kobject ownership.
- Integration role: implements the common driver-core pattern of exposing sets of related sysfs files, optionally inside a named subdirectory.
- Risks: update mode removes and recreates files, so failures can transiently drop existing entries. Visibility callbacks directly affect existence and mode and must stay consistent.
- Study notes: `SYSFS_GROUP_INVISIBLE` is treated specially, and named groups may disappear/reappear on update depending on first-visible result.
