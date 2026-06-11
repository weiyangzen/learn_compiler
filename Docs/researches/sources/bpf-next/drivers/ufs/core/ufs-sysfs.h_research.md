# Research: sources/bpf-next/drivers/ufs/core/ufs-sysfs.h

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs-sysfs.h`
- Purpose: sysfs entrypoint declarations for the UFS core and exported per-LUN attribute groups.
- Important symbols: `ufs_sysfs_add_nodes()`, `ufs_sysfs_remove_nodes()`, `ufs_sysfs_unit_descriptor_group`, `ufs_sysfs_lun_attributes_group`.
- Integration role: separates generic device-node setup from per-LUN group export.
- Risks/study notes: consumers need to attach the exported attribute groups to the right device type; header carries no config guards.
