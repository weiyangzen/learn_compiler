# Research: sources/bpf-next/fs/xfs/scrub/tempexch.h

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/tempexch.h`
- Purpose: small declaration header for tempfile content exchange support used by online repair.
- Important symbols: `struct xrep_tempexch` wraps `struct xfs_exchmaps_req`; exported helpers are `xrep_tempexch_trans_reserve`, `xrep_tempexch_trans_alloc`, and `xrep_tempexch_contents`.
- Dependencies: only available under `CONFIG_XFS_ONLINE_REPAIR`.
- Integration role: shared glue between per-object repair code and the lower-level mapping exchange implementation in `tempfile.c`.
- Risks: there are no fallback stubs here, so callers must already be repair-config-aware.
- Study notes: the abstraction is intentionally thin; almost all policy still lives in `tempfile.c`.
