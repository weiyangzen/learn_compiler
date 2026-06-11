# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_net.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_net.c`
- Purpose: RXE network datapath and lifecycle glue. It creates per-netns UDP tunnel sockets for RoCEv2, builds IPv4/IPv6+UDP headers for transmit, strips UDP on receive, manages loopback delivery, and reacts to netdevice state changes.
- Important symbols: `rxe_find_route*()` caches/revalidates `dst_entry` on RC QPs; `rxe_udp_encap_recv()` converts UDP tunnel packets into RXE packet format; `rxe_prepare()` chooses IPv4/IPv6 encapsulation and marks loopback; `rxe_xmit_packet()` gates send on QP state, generates ICRC, and routes to `rxe_send()` or `rxe_loopback()`.
- Dependencies/config: Linux networking (`sk_buff`, routing, UDP tunnel APIs, notifier APIs), RDMA core (`ib_gid_attr`, `ib_dispatch_event`), and RXE internals like `rxe_rcv()`, `rxe_icrc_generate()`, `rxe_ns_pernet_sk{4,6}()`. IPv6 support is conditional on `CONFIG_IPV6`; lock class reclassification is conditional on `CONFIG_DEBUG_LOCK_ALLOC`.
- Integration role: This is the boundary between RXE verbs/QP logic and the kernel IP stack. QPs in `rxe_qp.c` send via sockets prepared here; receive sockets feed packets into `rxe_recv.c`.
- Risks/study notes: Heavy lifetime/refcount coupling exists across `skb->sk`, QP refs, `ib_device_put()`, cached `dst`, and per-netns sockets. `rxe_init_packet()` notes a FIXME about netdev lifetime on `skb->dev`. RC QPs cache routes via `sk_dst_set()`, so route-cookie invalidation paths matter.
