# Research: sources/bpf-next/fs/erofs/sysfs.c

Source group: `group-003564-fafe221e8bf8`
Grouped report: `Docs/researches/groups/group-003564-fafe221e8bf8_research.md`

## `sources/bpf-next/fs/erofs/sysfs.c`
- **Purpose:** Defines EROFS global and per-superblock sysfs attributes, including feature advertisement and runtime tuning knobs.
- **Important symbols/config:** `struct erofs_attr`, attribute macros, `erofs_attr_show()`, `erofs_attr_store()`, `erofs_register_sysfs()`, `erofs_init_sysfs()`. Exposes per-sb knobs like `dir_ra_bytes`, `sync_decompress`, `drop_caches`; global `accel`; feature files such as `compr_cfgs`, `fragments`, `48bit`, `metabox`.
- **Dependencies:** Depends on `struct erofs_sb_info` layout offsets, compression helpers (`z_erofs_shrink_scan()`, crypto engine enable/disable/show), kernel kobject/kset/sysfs APIs, and superblock sysfs naming from `super.c`.
- **Integration role:** Publishes runtime state/control for mounted EROFS instances under the filesystem-wide sysfs hierarchy and provides a stable place to observe supported on-disk features.
- **Risks:** Offset-based generic attribute access is compact but fragile if struct layouts change; `attr.name` string matching for `sync_decompress` validation is easy to overlook; write handlers directly mutate live mount state and must remain range-checked.
- **Study notes:** There are three object layers: root kset `erofs`, per-mount `s_kobj`, and `features` object. Cleanup correctness depends on `kobject_put()` plus completion-based release synchronization.
