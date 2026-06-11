# Research: sources/bpf-next/fs/xfs/scrub/repair.h

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/repair.h`
Purpose: public repair API surface and build-time gating for `CONFIG_XFS_ONLINE_REPAIR`, including setup hooks, helpers, revalidators, and per-metadata repair entrypoints. Important configuration is the split between real declarations and no-repair stubs/macros (`xrep_notsupported`, `xrep_will_attempt`, `xrep_setup_nothing`, feature-specific `#ifdef CONFIG_XFS_RT` / `CONFIG_XFS_QUOTA`); study note: this header is the map of which scrub types are repair-capable and which helpers are expected to be callable from other scrub modules.
