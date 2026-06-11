# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_ib.c

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_ib.c`
- Purpose: implements the datagram-mode IB datapath and common CQ/NAPI plumbing: AH lifecycle, UD RX/TX DMA mapping, CQ polling, send completions, queue recovery, flush handling, and IB device up/down/open/stop flows.
- Important symbols/configuration: conditional `data_debug_level` module param, `ipoib_qp_state_validate_work()` to recover SQE QPs back to RTS, `ipoib_napi_schedule_work()` to force send-NAPI when the queue is stopped, and flush entry points `ipoib_ib_dev_flush_{light,normal,heavy}`.
- Integration role: this is the runtime bridge between netdev operations in `ipoib_main.c` and verbs resources created in `ipoib_verbs.c`. RX/TX pollers dispatch CM vs UD completions using WRID flag bits from `ipoib.h`.
- Dependencies: Linux SKB/GSO/NAPI APIs, RDMA CQ/QP verbs, netdev queue control, multicast/path flush helpers, and `rn_ops` callbacks from the underlying RDMA netdev implementation.
- Risks: many recovery paths are timeout-based and will forcibly unmap/free pending WRs if CQ drain stalls. `ipoib_send()` mutates GSO SKBs with `skb_pull()`, so caller expectations around headroom and checksum/offload support matter. Flush logic mixes admin state, port/GID/P_Key updates, and multicast/path invalidation; sequencing bugs here would be disruptive.
