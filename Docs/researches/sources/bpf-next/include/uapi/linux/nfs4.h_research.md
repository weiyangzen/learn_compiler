# Research: sources/bpf-next/include/uapi/linux/nfs4.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfs4.h`
Purpose: large constant set for NFSv4/v4.1/v4.2 protocol features. Important symbols: sizes for bitmaps/stateids/session IDs, access/share/open/ACE flags, exchange-id/session status flags, `NFS4_MAX_OPS`, many ACL-related masks. Integration role: central symbolic vocabulary for NFSv4 state, security, ACLs, and session negotiation. Risks/study notes: mostly constants, but numeric stability is essential because these flags are protocol-level.
