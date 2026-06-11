# Research: sources/bpf-next/fs/xfs/xfs_hooks.c

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_hooks.c`
- Purpose: thin wrapper around Linux blocking notifier chains for XFS live hooks.
- Important symbols/config: `xfs_hooks_init`, `xfs_hooks_add`, `xfs_hooks_del`, `xfs_hooks_call`; `xfs_hooks_add` asserts `struct xfs_hook.nb` is at offset 0.
- Dependencies/integration/risks: depends directly on `blocking_notifier_*` APIs and provides a small XFS-facing abstraction. There is little local policy here; the interesting behavior is controlled by the header’s config/static-key machinery.
