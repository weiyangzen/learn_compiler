# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_cm.c

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_cm.c`
- Purpose: implements IPoIB connected mode over InfiniBand CM/RC QPs, including connection setup/teardown, CM RX/TX rings, SRQ vs non-SRQ receive handling, PMTU feedback, and stale connection reaping.
- Important symbols/configuration: module param `ipoib_max_conn_qp` limits non-SRQ RC QPs; `IPOIB_CM_RX_*` timers drive LRU aging and teardown; `IPOIB_CM_COPYBREAK` copies small RX payloads into linear SKBs; `IPOIB_CM_IETF_ID` forms CM service IDs.
- Integration role: called from CQ polling in `ipoib_ib.c`, path/neighbor logic in `ipoib_main.c`, and transport setup in `ipoib_verbs.c`. It exposes sysfs `mode` via `ipoib_cm_add_mode_attr()` and switches RC traffic on per-neighbor basis using `ipoib_cm_create_tx()`/`ipoib_cm_send()`.
- Dependencies: RDMA CM (`ib_cm_*`), verbs (`ib_create_qp`, `ib_post_{recv,send}`), SA path data, Linux ICMP/ICMPv6 for too-big notifications, SKB/page/DMA APIs, and the device workqueue for async start/reap/drain tasks.
- Risks: completion/error handling is subtle. RX teardown depends on moving QPs through `ERR`/`LAST_WQE_REACHED`/drain states; timeout paths force cleanup if hardware wedges. TX completion counts packets even on failed WCs, noted by the inline FIXME. Lifetime of `tx->neigh` and list movement under `priv->lock` is a key study area.
