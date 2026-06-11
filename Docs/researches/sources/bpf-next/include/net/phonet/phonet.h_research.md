# Research: sources/bpf-next/include/net/phonet/phonet.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/phonet/phonet.h`
- Purpose: core in-kernel Phonet socket definitions, protocol registration hooks, sockaddr helpers, and send/bind/lookup APIs.
- Important symbols: `struct pn_sock` base embedding `struct sock`; helpers `pn_hdr`, `pn_msg`, sockaddr extraction functions, `phonet_protocol` registration structure, and protocol ops externs.
- Dependencies: Linux Phonet UAPI, skbuff, socket core.
- Integration role: shared foundation for Phonet datagram/PEP implementations and resource-based dispatch within the Phonet family.
- Risks/study notes: `pn_sock` must be first member of protocol-specific sockets; ioctl helper only handles resource add/delete and returns positive `1` for “not processed”, which callers must interpret correctly.
