# Research: sources/bpf-next/drivers/infiniband/core/sa.h

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/sa.h`
Purpose: small internal SA header for client refcount helpers and multicast/SA query declarations not in public headers.

- Important symbols: inline `ib_sa_client_get()` / `ib_sa_client_put()`, `ib_sa_mcmember_rec_query()`, and multicast init/cleanup prototypes `mcast_init()` / `mcast_cleanup()`.
- Dependencies: `struct ib_sa_client`, `struct ib_sa_mcmember_rec`, `struct ib_sa_query` from `rdma/ib_sa.h`.
- Integration role: shared by `sa_query.c` and multicast support.
- Risks: none beyond normal refcount/completion pairing.
- Study notes: `users` completion semantics are simple: unregister waits until outstanding queries drop the last ref.
