# Research: sources/bpf-next/fs/sysfs/file.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/sysfs/file.c`
- Purpose: sysfs regular and binary file implementation on top of kernfs.
- Important symbols: `sysfs_kf_seq_show()` runs `sysfs_ops->show()` through `seq_file`; `sysfs_kf_write()` calls `sysfs_ops->store()`; `sysfs_add_file_mode_ns()` and `sysfs_add_bin_file_mode_ns()` pick a `kernfs_ops` variant based on read/write/prealloc/mmap capabilities; `sysfs_notify()` triggers poll/notify on an attribute; `sysfs_emit()` / `sysfs_emit_at()` are PAGE_SIZE-aware formatting helpers.
- Dependencies: `kobject`/`kobj_type->sysfs_ops`, kernfs open-file callbacks, lockdep keys, seq_file, VFS setattr path, and optional binary attribute mmap/llseek hooks.
- Integration role: converts driver/core `attribute` and `bin_attribute` descriptors into concrete kernfs files with standardized show/store behavior and notification semantics.
- Risks: sysfs text buffers are PAGE_SIZE-bounded; oversized `show()` results are truncated and warned. Self-removal needs `sysfs_break_active_protection()` / `sysfs_unbreak_active_protection()` to avoid active-reference deferral issues.
- Study notes: distinguish normal text attributes from `SYSFS_PREALLOC` attributes and from `bin_attribute` handling; the dispatch tables encode that split.
