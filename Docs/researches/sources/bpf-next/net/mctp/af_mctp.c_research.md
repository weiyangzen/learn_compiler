# Research: sources/bpf-next/net/mctp/af_mctp.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mctp/af_mctp.c`
- Purpose: AF_MCTP datagram socket implementation, bind/connect/sendmsg/recvmsg, tag ioctls, socket lifecycle, and module init/exit.
- Important symbols: `mctp_bind`, `mctp_connect`, `mctp_sendmsg`, `mctp_recvmsg`, `mctp_ioctl_{alloctag,droptag}`, `mctp_sk_hash/unhash`, `mctp_pf_create`.
- Dependencies: route/device/neigh subsystems, socket core, tag/key logic from `route.c`, tracepoints from `<trace/events/mctp.h>`.
- Integration role: user API entrypoint for MCTP; converts sockaddr parameters into route lookups or direct-addressing destinations, and receives reassembled payloads from route input.
- Risks: bind/connect semantics are strict and subtle around `MCTP_NET_ANY`; tag allocation unwind paths depend on lock ordering correctness; direct addressing is opt-in via `MCTP_OPT_ADDR_EXT`.
- Study notes: first payload byte is socket-exposed `smctp_type`; recv reconstructs `sockaddr_mctp` from skb control block and MCTP header rather than from a sideband route object.
