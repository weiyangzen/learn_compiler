# Research: sources/bpf-next/fs/xfs/libxfs/xfs_ondisk.h

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_ondisk.h`
Purpose: compile-time structural ABI checker for on-disk and UABI structs.

Important symbols/configuration:
- Assertion macros: `XFS_CHECK_STRUCT_SIZE`, `XFS_CHECK_OFFSET`, `XFS_CHECK_VALUE`, `XFS_CHECK_SB_OFFSET`.
- `xfs_check_ondisk_structs()`: large `static_assert` bundle covering dinodes, btrees, dir/attr blocks, log item formats, superblock fields, parent-pointer ioctls, and selected ioctl UABI structs.

Dependencies:
- Requires definitions of nearly all public on-disk structures, including those from `xfs_log_format.h`.

Integration role:
- Guards binary compatibility across compiler, architecture, and code changes.
- Acts as a regression net for every packed/logged/ondisk structure in this subset.

Risks:
- Any struct/layout change trips build-time assertions immediately; intentional format changes require coordinated updates everywhere.
- Comments note architecture-specific exceptions and historical discrepancies, especially 32-bit/i386 padding issues.

Study notes:
- This file is the quickest way to identify which structures are ABI-critical and what their exact sizes/offsets must be.
- The checks cover both disk format and some ioctl userspace ABI.
