# Research: sources/bpf-next/include/linux/sunrpc/msg_prot.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/msg_prot.h`
Purpose: core ONC RPC protocol constants and sizing macros. Important symbols/config: auth flavor enum/pseudoflavors, reply/auth status enums, record-fragment definitions, `RPC_MAX_AUTH_SIZE`, header-size maxima, rpcbind netid constants, and universal-address length bounds. Dependencies/integration: used throughout XDR marshaling, client/server auth, rpcbind, and transport framing. Risks/study notes: all numeric values are protocol ABI; fragment-size and header-size macros directly constrain buffer allocation and framing logic.
