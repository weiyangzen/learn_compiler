# Research: sources/bpf-next/fs/xfs/scrub/reap.h

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/reap.h`
- Purpose: exposes block-reaping APIs and buffer-scan helpers for repair code.
- Important symbols: `xrep_reap_agblocks`, `xrep_reap_fsblocks`, `xrep_reap_ifork`, `xrep_reap_metadir_fsblocks`, optional `xrep_reap_rtblocks`, and `struct xrep_bufscan` with `xrep_bufscan_max_sectors` / `xrep_bufscan_advance`.
- Dependencies/integration: abstracts over AG, fsblock, realtime, and inode-fork cleanup paths while leaving ownership and bitmap construction to callers.
- Risks/study notes: the header documents that `xrep_reap_ifork` must not be used for arbitrary ondisk fork cleanup without satisfying its lock/state assumptions; realtime support is feature-gated with an `-EOPNOTSUPP` stub.
