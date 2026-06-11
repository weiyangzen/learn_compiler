# Research: sources/bpf-next/fs/xfs/xfs_hooks.h

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_hooks.h`
- Purpose: declares the hook abstraction and compiles it away when `CONFIG_XFS_LIVE_HOOKS` is disabled.
- Important symbols/config: `struct xfs_hooks`, `struct xfs_hook`, `xfs_hook_fn_t`, `xfs_hook_setup`; `DEFINE_STATIC_XFS_HOOK_SWITCH`, `xfs_hooks_switch_on/off`, and `xfs_hooks_switched_on` wrap static keys to avoid notifier overhead when no hooks are active.
- Dependencies/integration/risks: integration point for optional live instrumentation. The comment about `static_branch_{inc,dec}` is operationally important: callers must avoid holding locks that can conflict with reclaim/writeback because jump-label patching can take the CPU hotplug lock. In the `#else` path the API surface is intentionally reduced to no-op macros, so callers must be conditionally structured.
