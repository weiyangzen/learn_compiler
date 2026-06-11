# Research: sources/bpf-next/include/uapi/linux/rds.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/rds.h`
- Purpose/integration: large socket/UAPI surface for RDS transport, covering socket options, ioctl-style info queries, congestion notifications, RDMA control messages, tracing, and info dump record layouts.
- Key symbols/deps: depends on `linux/types.h`, `linux/socket.h`, `linux/in6.h`; defines SOL_RDS options, cmsg types, info-query IDs, many packed info structs for IPv4/IPv6 connections/messages/sockets, congestion monitor helpers, RDMA cookie/types/argument structs, atomic op args, completion notifications, and zero-copy cookie structs.
- Risks/study notes: this header mixes network byte order fields, packed structs, pointer-as-integer addresses, and transport-specific semantics; RDMA-related flags are reused across multiple structs and must be interpreted consistently.
