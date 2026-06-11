# Research: sources/bpf-next/fs/lockd/share.h

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/share.h`
- Purpose: declarations for DOS share management in lockd.
- Important symbols: `LOCKD_SHARE_SVID` synthetic lockowner id; `struct nlm_share` with owner handle, access mode, deny mode, and links to host/file; prototypes for `nlmsvc_share_file()`, `nlmsvc_unshare_file()`, and `nlmsvc_traverse_shares()`.
- Dependencies/configuration: depends on `struct nlm_host`, `struct nlm_file`, and `xdr_netobj`; implemented elsewhere.
- Integration role: extends lockd beyond byte-range locks to NLM share semantics, while reusing the same host/file infrastructure.
- Risks: only declarations are visible here, so behavior and locking rules are not present in this subset.
- Study notes: useful mostly as a type/prototype reference when reading server-side lockd code outside this work item.
