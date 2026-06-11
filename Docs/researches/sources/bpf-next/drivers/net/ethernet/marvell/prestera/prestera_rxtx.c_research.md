# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_rxtx.c

Source group: `group-002544-968470bed118`
Grouped report: `Docs/researches/groups/group-002544-968470bed118_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_rxtx.c`
- Purpose: SDMA-based RX/TX datapath for Prestera switch ports, including descriptor/ring management, NAPI receive polling, DSA tag handling, and transmit submission.
- Important symbols/configuration: `struct prestera_sdma_desc`; fixed queue sizes (`PRESTERA_SDMA_RX_QUEUE_NUM` = 8, RX/TX descriptors per queue = 1000, TX burst = 64); register offsets for RX/TX queue control; `prestera_sdma_rx_poll()`, `prestera_sdma_xmit()`, and `prestera_rxtx_process_skb()` are the main hot paths.
- Dependencies: DMA pool and DMA mapping APIs, NAPI/workqueue/spinlock infrastructure, Prestera HW register access (`prestera_write/read`, `prestera_hw_rxtx_init`, event registration), DSA parsing/building helpers, and devlink trap reporting.
- Integration role: `prestera_rxtx_switch_init()` brings up global SDMA resources per switch, `prestera_rxtx_port_init()` adjusts netdev headroom for DSA tags, and `prestera_rxtx_xmit()` adds/removes the Prestera DSA header around Ethernet frames.
- Risks: several init error paths rely on later `*_fini()` cleanup and assume partially initialized rings are safe; TX path always returns `NETDEV_TX_OK` and drops on resource exhaustion, so upper layers do not backpressure; RX fallback in `prestera_sdma_rx_skb_get()` copies data into a fresh skb on refill failure, which preserves packets but increases CPU cost; mapping address computation uses `map_addr + pa`, so correctness depends on HW-provided translation contract.
- Study notes: RX handling strips Ethernet header first, parses the DSA header from the pulled area, then rewrites the frame back into standard Ethernet layout before `eth_type_trans()`. TX uses a single shared ring protected by `tx_lock`, not per-port TX queues.
