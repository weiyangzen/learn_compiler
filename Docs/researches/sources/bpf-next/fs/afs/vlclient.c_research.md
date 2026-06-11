# Research: sources/bpf-next/fs/afs/vlclient.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/afs/vlclient.c`
Purpose: VL/YFS VL client stubs for volume lookup, server-address lookup, capability probing, and cell-name lookup. Important symbols are the `afs_call_type` descriptors plus unmarshallers such as `afs_deliver_vl_get_entry_by_name_u()`, `afs_deliver_vl_get_addrs_u()`, `afs_deliver_yfsvl_get_endpoints()`, and synchronous wrappers that copy `call->{error,abort_code,responded}` back into `afs_vl_cursor`. Integration is with the generic AFS call engine, XDR structs, RXRPC peers, and later server-list construction; study the careful network byte-order handling and note protocol-validation risks around counts, endpoint types, and partially consumed replies.
