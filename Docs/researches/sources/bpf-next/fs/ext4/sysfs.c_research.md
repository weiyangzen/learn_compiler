# Research: sources/bpf-next/fs/ext4/sysfs.c

Source group: `group-003575-08b60fa3bad0`
Grouped report: `Docs/researches/groups/group-003575-08b60fa3bad0_research.md`

## `sources/bpf-next/fs/ext4/sysfs.c`
- Purpose: sysfs and procfs exposure for per-filesystem ext4 runtime state, tuning knobs, counters, and supported feature advertisements.
- Important symbols/configuration:
  - Attribute metadata type: `struct ext4_attr` with `attr_id`, pointer mode (`ptr_explicit`, `ptr_ext4_sb_info_offset`, `ptr_ext4_super_block_offset`), size, and offset/pointer union.
  - Macro-generated attributes populate `ext4_attrs[]` and `ext4_feat_attrs[]`; groups exported via `ATTRIBUTE_GROUPS(ext4)` and `ATTRIBUTE_GROUPS(ext4_feat)`.
  - Show/store dispatch: `ext4_attr_show()`, `ext4_attr_store()`, with generic helpers `ext4_generic_attr_show()` and `ext4_generic_attr_store()`.
  - Writable knobs include `reserved_clusters`, `inode_readahead_blks`, allocator tuning fields, ratelimit parameters, `sb_update_sec`, `sb_update_kb`, and `err_report_sec`.
  - Proc entries created under `fs/ext4/<sb-id>/`: `options`, `es_shrinker_info`, `fc_info`, `mb_groups`, `mb_stats`, `mb_structs_summary`.
- Dependencies/integration:
  - Pulls data from `struct ext4_sb_info` and on-disk `struct ext4_super_block`.
  - Relies on functions from `super.c` and other ext4 subsystems: `print_daily_error_info()`, `ext4_seq_options_show()`, fast-commit and mballoc seq show ops, `ext4_notify_error_sysfs()`.
  - Uses kobject lifecycle with completion in `ext4_sb_release()`; teardown ordering matters with `ext4_put_super()`.
- Integration role:
  - Provides the operator/debug surface for a mounted ext4 instance and a global `/sys/fs/ext4/features` capability view.
  - Also exposes procfs observability for mount options and allocator/fast-commit internals.
- Risks:
  - Generic pointer-offset attribute machinery is compact but easy to misuse if type/endianness expectations are wrong.
  - Some stores update live runtime fields directly with little synchronization beyond the underlying field type.
  - `trigger_fs_error` intentionally injects ext4 errors; gated only by `CAP_SYS_ADMIN`.
  - Timer handling in `err_report_sec_store()` must stay aligned with timer setup/teardown in mount/unmount code.
- Study notes:
  - Start with `ext4_attrs[]` to see the supported ABI surface.
  - Then read `ext4_attr_show()` / `ext4_attr_store()` to understand which fields are raw, transformed, or validated.
  - `calc_ptr()` is the key abstraction for how one attribute definition maps to live memory.
