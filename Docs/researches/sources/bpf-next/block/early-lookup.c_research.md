# Research: sources/bpf-next/block/early-lookup.c

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/early-lookup.c`
- Implements early-boot block-device lookup before the root filesystem is mounted.
- Supports multiple syntaxes in `early_lookup_bdev()`: `PARTUUID=`, `PARTLABEL=`, `/dev/<name>`, `<major>:<minor>`, and raw encoded device numbers. `devt_from_partuuid()` also supports `/PARTNROFF=%d`.
- Dependencies: `block_class` iteration, `partition_meta_info` (`uuid`, `volname`), and helper functions like `part_devt()` and `new_decode_dev()`.
- Integration role is boot-time root-device resolution and diagnostics; `printk_all_partitions()` prints currently known block devices when root lookup fails.
- Risks/study notes: this only matches partition-table metadata, not filesystem UUIDs; parsing is deliberately strict for `PARTUUID`; device names with slashes are normalized to `!` to match internal naming.
