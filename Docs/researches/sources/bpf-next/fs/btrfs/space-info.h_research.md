# Research: sources/bpf-next/fs/btrfs/space-info.h

Source group: `group-003544-3d0d1f0c2ced`
Grouped report: `Docs/researches/groups/group-003544-3d0d1f0c2ced_research.md`

## `sources/bpf-next/fs/btrfs/space-info.h`
Purpose: declaration layer for Btrfs space-info objects, reservation/reclaim enums, and inline accounting helpers.

- Important symbols/configuration:
  `enum btrfs_reserve_flush_enum` defines reservation aggressiveness, including no-flush, limited reclaim, full reclaim, data-specific reclaim, and emergency bypass.
  `enum btrfs_flush_state` defines reclaim-machine ordering; comments note order matters for metadata reclaim.
  `enum btrfs_space_info_sub_group` names zoned sub-groups (`DATA_RELOC`, `TREELOG`), but `BTRFS_SPACE_INFO_SUB_GROUP_MAX` is `1`, so only one sub-group slot exists.
  `struct btrfs_space_info` is the central accounting object: totals, used/pinned/reserved/may_use, readonly and zone-unusable bytes, reclaim knobs/counters, ticket queues, block-group lists, sysfs objects, and reclaim-mode booleans.
  `DECLARE_SPACE_INFO_UPDATE(...)` generates checked inline mutators for `bytes_may_use`, `bytes_pinned`, and `bytes_zone_unusable`, including tracepoints and underflow WARNing.
  `btrfs_space_info_used()` defines the canonical “used” sum with optional `bytes_may_use`.
- Dependencies visible here:
  kernel locking/list/kobject/wait/rwsem infrastructure, trace events, RAID-type constants from `volumes.h`.
- Integration role:
  this header fixes the accounting ABI used by reservation code, reclaim workers, block-group management, sysfs export, and tracing.
- Risks:
  `btrfs_space_info_used()` requires the caller to hold `s_info->lock`; misuse would silently race.
  The update macros saturate underflow to zero after `WARN_ON`, which avoids wrap but can mask earlier accounting corruption.
  The sub-group max of `1` is easy to miss when reading subgroup enum values.
- Study notes:
  understand `bytes_used`, `bytes_reserved`, `bytes_may_use`, and `bytes_pinned` separately; most higher-level behavior in `space-info.c` is just moving bytes among these fields.
