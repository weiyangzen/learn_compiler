# Research: sources/bpf-next/fs/afs/Kconfig

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/Kconfig`
Purpose: build configuration for the AFS client and optional debugging/cache features. Important options: `AFS_FS`, `AFS_DEBUG`, `AFS_FSCACHE`, `AFS_DEBUG_CURSOR`.
Integration role: selects networking, RxRPC, DNS resolver, netfs support, and Kerberos crypto prerequisites for the client.
Study notes: help text still says “experimental” and “currently only supports unsecured read-only AFS access”, which may lag implementation details visible elsewhere.
