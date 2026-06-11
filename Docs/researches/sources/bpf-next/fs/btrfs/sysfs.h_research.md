# Research: sources/bpf-next/fs/btrfs/sysfs.h

Source group: `group-003545-19868a15e0b0`
Grouped report: `Docs/researches/groups/group-003545-19868a15e0b0_research.md`

## `sources/bpf-next/fs/btrfs/sysfs.h`
- Purpose: public interface for Btrfs sysfs support and read-policy parsing.
- Important symbols: `enum btrfs_feature_set` defines compat, compat_ro, and incompat namespaces; exported functions cover init/exit, per-fsid mount/unmount hooks, per-device add/remove/update, space-info/RAID exposure, qgroup sysfs management, feature formatting, and `btrfs_read_policy_to_enum()`.
- Dependencies: forward-declares core Btrfs structs and relies on kernel attributes like `__init` and `__cold`. Experimental-only exports are wrapped in `#ifdef CONFIG_BTRFS_EXPERIMENTAL`.
- Integration role: this is the bridge used by other Btrfs subsystems to notify sysfs about lifecycle events such as discovered FSIDs, mounted filesystems, device renumbering, sprout fsid changes, and qgroup creation/deletion.
- Risks: header surface is broad and stateful; callers must match add/remove pairs correctly and respect config-conditional entry points.
- Study notes: pair this header with `sysfs.c` to map each exported lifecycle hook to the concrete directory/attribute creation it triggers.
