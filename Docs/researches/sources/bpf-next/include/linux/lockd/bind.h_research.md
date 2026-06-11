# Research: sources/bpf-next/include/linux/lockd/bind.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lockd/bind.h`
- Purpose: interface between lockd, NFS client, and nfsd for network lock manager operations.
- Important symbols: `struct nlmsvc_binding`, global `nlmsvc_ops`, `struct nlmclnt_initdata`, `struct nlmclnt_operations`, and exported client/server lifecycle and request functions.
- Dependencies/integration: ties together file locking, RPC clients/tasks, network namespaces, credentials, and NFS file handles.
- Risks/study notes: callbacks let callers alter RPC unlock behavior and manage per-call state; the header exposes only contracts, so lifetime/ownership of `data` passed through `nlmclnt_proc()` must be understood from implementation sites.
