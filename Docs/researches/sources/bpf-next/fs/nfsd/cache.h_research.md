# Research: sources/bpf-next/fs/nfsd/cache.h

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/cache.h`
- Purpose: Interface and data structure definitions for NFSD’s duplicate reply cache.
- Important symbols/configuration: `struct nfsd_cacherep` stores request key material, reply state/type, and either a reply vector or status; enums define cache state (`RC_UNUSED/INPROG/DONE`), lookup outcomes (`RC_DROPIT/REPLY/DOIT`), and reply types (`RC_NOCACHE/REPLSTAT/REPLBUFF`); `RC_EXPIRE` and `RC_CSUMLEN` tune cache behavior.
- Dependencies/integration: Used by NFSD request dispatch paths to deduplicate retransmitted requests and replay cached replies.
- Risks/study notes: Space optimization is explicit: `sockaddr_in6` is used instead of `sockaddr_storage`. The key layout is cacheline-conscious, suggesting hot-path sensitivity.
