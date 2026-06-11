# Research: sources/bpf-next/fs/xfs/xfs_extfree_item.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_extfree_item.c`
- Implements deferred extent-free intent/done logging: EFI/EFD allocation, formatting, release, deferred-op plumbing, recovery, relogging, and RT/AGFL specializations.
- Core symbols are `struct xfs_efi_log_item`, `struct xfs_efd_log_item`, `xfs_extent_free_defer_type`, `xfs_agfl_free_defer_type`, and `xfs_rtextent_free_defer_type`. Dependencies span log item ops, AIL lifetime, deferred-op engine, extent free routines, log recovery, RT group locking, and corruption validation of recovered extents.
- Highest-risk areas are refcount/lifetime ordering between EFI and EFD, cross-arch log-format copying (`32`/`64` variants), and `-EAGAIN` transaction-roll handling via `xfs_efd_from_efi`. Study note: this file is a good example of XFS intent-item protocol design.
