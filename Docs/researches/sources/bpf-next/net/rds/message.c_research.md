# Research: sources/bpf-next/net/rds/message.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/message.c`
- Purpose: core `rds_message` allocation, lifetime, header/extension encoding, user-copy and zerocopy payload setup, and flush/unmap wait semantics.
- Important symbols: `rds_message_alloc`/`rds_message_alloc_sgs`; extension helpers `rds_message_add_extension`, `rds_message_next_extension`, `rds_message_add_rdma_dest_extension`; lifecycle in `rds_message_put` -> `rds_message_purge`; zerocopy completion path via `rds_rm_zerocopy_callback`.
- Dependencies/integration/risks: central to send path, loopback, RDMA, atomic ops, and recv-to-user copies; header extension packing is limited by `RDS_HEADER_EXT_SPACE`; risks are refcount ownership across socket/transport, mixed page ownership for zerocopy vs copied payloads, and silent extension drop when space runs out.
