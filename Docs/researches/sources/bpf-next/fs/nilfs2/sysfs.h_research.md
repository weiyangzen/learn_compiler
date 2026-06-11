# Research: sources/bpf-next/fs/nilfs2/sysfs.h

Source group: `group-003625-88b430ffa21e`
Grouped report: `Docs/researches/groups/group-003625-88b430ffa21e_research.md`

## `sources/bpf-next/fs/nilfs2/sysfs.h`
- Purpose: declares the sysfs-facing data structures and macro layer used to build NILFS attribute objects and subgroup arrays.
- Important symbols/configuration: `NILFS_ROOT_GROUP_NAME`; `struct nilfs_sysfs_dev_subgroups`; attribute struct generators `NILFS_KOBJ_ATTR_STRUCT`, `NILFS_DEV_ATTR_STRUCT`, `NILFS_CP_ATTR_STRUCT`; convenience macros like `NILFS_*_RO_ATTR`, `NILFS_*_RW_ATTR`, and `NILFS_*_ATTR_LIST`.
- Dependencies: Linux `sysfs.h`; forward declarations of `struct the_nilfs` and `struct nilfs_root` are assumed by the generated function pointer types.
- Integration role: `sysfs.c` depends on these macros to define ABI-visible attributes without hand-writing repetitive boilerplate.
- Risks: `NILFS_SEGMENTS_RW_ATTR(name)` expands to `NILFS_RW_ATTR(segs_info, name)` rather than `segments`; that looks like a latent typo and would miscompile if a writable segments attribute were added.
- Study notes: the custom attribute structs intentionally embed `struct attribute` first, so `container_of()` in `sysfs.c` can recover the typed wrapper.
