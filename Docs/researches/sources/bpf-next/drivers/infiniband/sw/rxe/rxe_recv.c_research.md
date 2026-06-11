# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_recv.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_recv.c`
- Purpose: Top-level receive path after UDP decapsulation: validate packet headers, identify target QP or multicast group, verify keys/addresses, and enqueue to requester/completer queues.
- Important symbols: `hdr_check()` resolves QP and validates BTH/QPN/type/state; `rxe_chk_dgid()` accepts loopback, multicast, or local-GID-matching traffic; `rxe_rcv()` parses opcode/mask, rejects malformed/unknown packets, checks ICRC, and dispatches; `rxe_rcv_mcast_pkt()` clones multicast packets across attached QPs.
- Dependencies/config: Depends on opcode metadata, header accessors, pool lookups, multicast registry, and `rxe_resp_queue_pkt()` / `rxe_comp_queue_pkt()`.
- Integration role: It is the ingress handoff from network transport to per-QP state machines.
- Risks/study notes: The explicit unknown-opcode guard prevents length underflow/OOB reads during ICRC handling. Refcounting is delicate for multicast clones, QP refs, and `ib_device_put()` on all drop/consume paths.
