# Research: sources/bpf-next/fs/xfs/xfs_extfree_item.h

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_extfree_item.h`
- Declares kernel-only EFI/EFD in-core formats, cache globals, size helpers, and the small public API for deferred extent-free setup and log-space accounting.
- Important symbols are `XFS_EFI_MAX_FAST_EXTENTS`, `XFS_EFD_MAX_FAST_EXTENTS`, `xfs_efi_log_item_sizeof`, and `xfs_efd_log_item_sizeof`.
- Integration role is to expose the logging/deferred-free contract to other XFS subsystems. Study note: the long comment explains the two-reference EFI lifetime model, which is essential for reading the `.c` file.
