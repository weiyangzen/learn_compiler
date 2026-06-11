# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_multicast.c

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_multicast.c`
- Purpose: manages IPoIB multicast state, including broadcast group setup, SA joins/leaves, send-only multicast emulation, multicast restart on address list changes, and debug iterators.
- Important symbols/configuration: optional `mcast_debug_level`; `SENDONLY_FULLMEMBER_JOIN` enables special join requests; backoff is exponential via `IPOIB_MAX_BACKOFF_SECONDS`; queue caps are enforced by `IPOIB_MAX_MCAST_QUEUE`.
- Integration role: started/stopped from device up/down flows in `ipoib_ib.c`; transmit path calls `ipoib_mcast_send()` from `ipoib_main.c`; neighbor cleanup and multicast flush interact closely when paths or devices are torn down.
- Dependencies: IB SA multicast APIs, RDMA AH creation, netdev multicast address list APIs, SKB queues, and the driver’s per-device workqueue.
- Risks: broadcast join completion is the gate for broader multicast progress and carrier-on. Send-only groups intentionally persist even after failed joins, with packet drops after limited retries. The code relies on careful transitions among `BUSY`, `ATTACHED`, `SENDONLY`, and `FOUND` flags to avoid duplicate joins or stale entries.
