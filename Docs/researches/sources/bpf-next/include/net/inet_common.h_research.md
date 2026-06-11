# Research: sources/bpf-next/include/net/inet_common.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inet_common.h`
- Purpose: shared IPv4/IPv6 socket operation declarations and a few common GRO/GSO helpers.
- Important symbols: exported `proto_ops` objects, generic connect/bind/listen/send/recv/ioctl helpers, control-socket create/destroy, and `indirect_call_gro_receive`.
- Dependencies/integration: broad glue layer between protocol families and generic socket code.
- Risks/study notes: several functions take `struct sockaddr_unsized *`, reflecting newer size-aware socket-address handling; the indirect GRO wrapper shares the recursion/flush semantics from `gro.h`.
