# Research: sources/bpf-next/fs/xfs/scrub/orphanage.h

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/orphanage.h`
- Purpose: exposes orphanage and adoption APIs, with online-repair feature gating.
- Important symbols: `xrep_orphanage_try_create`, lock helpers, `xrep_orphanage_can_adopt`, and `struct xrep_adoption`, which carries target name, parent-pointer args, reservation sizes, and `bump_child_nlink`.
- Dependencies/integration: ties scrub/repair code to orphanage support without forcing all callers to understand dcache or transaction details; when `CONFIG_XFS_ONLINE_REPAIR` is off, most functionality compiles away.
- Risks/study notes: `xrep_orphanage_try_create` deliberately treats `-ENOENT`, `-ENOTDIR`, and `-ENOSPC` as soft failures, meaning repair may continue without adoption capability. Callers must handle “orphanage unavailable” as normal.
