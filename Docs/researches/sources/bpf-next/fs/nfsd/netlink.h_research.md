# Research: sources/bpf-next/fs/nfsd/netlink.h

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/netlink.h`
- Purpose: generated declarations for the nfsd generic-netlink family and its handlers.
- Important symbols: `extern` declarations for shared policy arrays, all `nfsd_nl_*_doit/dumpit` handler prototypes, and `nfsd_nl_family`.
- Dependencies/configuration: tied directly to the same YAML/UAPI source as `netlink.c`.
- Integration role: header contract for the implementation files that provide the actual netlink handlers.
- Risks/study notes: `_LINUX_NFSD_GEN_H` naming reflects generated code, not the hand-written nfsd header style.
