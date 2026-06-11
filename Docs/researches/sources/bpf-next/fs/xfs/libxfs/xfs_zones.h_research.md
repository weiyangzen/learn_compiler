# Research: sources/bpf-next/fs/xfs/libxfs/xfs_zones.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_zones.h`
Purpose: declares zoned-RT validation API and core zone reservation constants for GC/open-zone policy.

Important symbols/configuration:
- `XFS_GC_ZONES`, `XFS_RESERVED_ZONES`, `XFS_MIN_ZONES` encode minimum zone inventory for GC and user writes.
- `XFS_OPEN_GC_ZONES`, `XFS_MIN_OPEN_ZONES`, `XFS_DEFAULT_MAX_OPEN_ZONES` define open-zone policy defaults.
- Declares `xfs_validate_blk_zone`.

Dependencies/integration:
- Intended for zoned RT allocator / mount-time zone enumeration logic.
- Constants encode policy assumptions, not block-layer facts.

Risks:
- The reserve constants are policy-sensitive; changing them alters allocator/GC headroom assumptions.
- Header does not carry rationale beyond comments, so consumers must preserve intended semantics.

Study notes:
- The comments are operationally important: XFS reserves extra slack to guarantee GC forward progress rather than exact minimum bookkeeping.
