# Research: sources/bpf-next/fs/sysfs/sysfs.h

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/sysfs/sysfs.h`
- Purpose: internal sysfs header exposing cross-file internals.
- Important symbols: `sysfs_root_kn`, `sysfs_symlink_target_lock`, `sysfs_warn_dup()`, file creation helpers, and `sysfs_create_link_sd()`.
- Dependencies: `linux/sysfs.h` and the kernfs-facing internal split across `dir.c`, `file.c`, `symlink.c`, `mount.c`.
- Integration role: shared internal ABI for sysfs implementation units.
- Study notes: small but useful for mapping the private surface area sysfs exposes internally.
