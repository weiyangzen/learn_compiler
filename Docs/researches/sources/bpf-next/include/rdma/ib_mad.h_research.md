# Research: sources/bpf-next/include/rdma/ib_mad.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_mad.h`
Purpose: main RDMA management datagram API and wire-format definitions, including MAD/RMPP/SA/vendor/class-port-info structures and the kernel MAD agent/send/recv interface. Important symbols: management class/method/status constants; packed header structs (`ib_mad_hdr`, `ib_rmpp_hdr`, `ib_sa_hdr`, `ib_mad`, `ib_sa_mad`, etc.); notice/class port info structs; send/recv buffer and completion structs; agent registration types; and APIs like `ib_register_mad_agent()`, `ib_post_send_mad()`, `ib_create_send_mad()`, `ib_modify_mad()`, `ib_free_recv_mad()`. Dependencies/integration: foundational layer for CM/SA/SMI/PMA and vendor MAD consumers, coupled to `ib_verbs` QPs/AHs/WCs and uapi user MAD flags. Risks are protocol-layout fragility (`__packed`, fixed-size payload constants), nontrivial ownership rules for send/recv buffers, and RMPP segmentation semantics that callers must get exactly right; study note: comments here are unusually operational and effectively document the send/receive contract.
