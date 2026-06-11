# Research: sources/bpf-next/include/uapi/linux/rxrpc.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/rxrpc.h`
- Purpose: UAPI for AF_RXRPC addresses, socket options, control messages, security levels, abort codes, and challenge metadata.
- Important symbols/config: `sockaddr_rxrpc`, socket opts `RXRPC_*`, cmsg type enum `rxrpc_cmsg_type`, security level/index constants, many abort code namespaces, and challenge structs `rxrpc_challenge`/`rxgk_challenge`.
- Dependencies/integration: uses IPv4/IPv6 socket address types; integrates with sendmsg/recvmsg control-message workflows.
- Risks: many negative local abort codes coexist with large positive protocol/security abort spaces; applications must not conflate them. Some options are deprecated (`RXRPC_EXCLUSIVE_CONNECTION`).
- Study notes: this header is more protocol-control oriented than data-structure heavy; the cmsg enum is the main operational map.
