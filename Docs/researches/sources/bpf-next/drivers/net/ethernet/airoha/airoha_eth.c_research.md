# Research: sources/bpf-next/drivers/net/ethernet/airoha/airoha_eth.c

Source group: `group-002382-1e2dc8860613`
Grouped report: `Docs/researches/groups/group-002382-1e2dc8860613_research.md`

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_eth.c`
Purpose: platform Ethernet driver for Airoha SoCs. It initializes FE/QDMA hardware, manages RX/TX rings with NAPI and page_pool, registers one netdev per GDM child node, integrates with PPE offload, DSA metadata, ethtool stats, and TC offloads (ETS, HTB, ingress policing).

Important symbols/configuration:
- Basic MMIO helpers: `airoha_rr()`, `airoha_wr()`, `airoha_rmw()`.
- QDMA IRQ/NAPI core: `airoha_qdma_set_irqmask()`, `airoha_irq_handler()`, RX poll `airoha_qdma_rx_napi_poll()`, TX completion poll `airoha_qdma_tx_napi_poll()`.
- RX path uses page-pool backed descriptor rings: `airoha_qdma_init_rx_queue()`, `airoha_qdma_fill_rx_queue()`, `airoha_qdma_rx_process()`.
- TX path uses descriptor rings plus per-entry bookkeeping lists: `airoha_qdma_init_tx_queue()`, `airoha_dev_xmit()`, `airoha_qdma_cleanup_tx_queue()`.
- FE bring-up/config is centralized in `airoha_fe_init()`, with helpers for VIP rules, PSE queue reservation, VLAN table clearing, forwarding configuration, and loopback setup.
- Netdev lifecycle is `airoha_dev_init/open/stop/change_mtu/start_xmit/get_stats64/set_macaddr/setup_tc`.
- SoC differentiation is data-driven via `struct airoha_eth_soc_data` and per-SoC ops for source-port/VIP mapping (`en7581_soc_data`, `an7583_soc_data`).
- Probe/remove path: `airoha_probe()` allocates global state, resets hardware, initializes FE/QDMA/PPE, creates a dummy threaded-NAPI netdev, allocates per-port netdevs from child DT nodes, then registers them.

Dependencies:
- Platform/of/reset frameworks, page_pool, NAPI, netdev, ethtool, TC offload APIs, DSA metadata, DMA API, and reserved-memory support.
- Strong dependence on unseen local headers `airoha_regs.h` and `airoha_eth.h` for register definitions, structs, constants, and helper macros.
- Calls out to unseen PPE-side functions such as `airoha_ppe_init()`, `airoha_ppe_deinit()`, `airoha_ppe_set_cpu_port()`, `airoha_ppe_setup_tc_block_cb()`, `airoha_ppe_check_skb()`.

Integration role:
- Acts as the front-end datapath driver tying SoC FE/QDMA hardware to Linux networking and to the companion PPE/NPU blocks.
- Uses one shared dummy netdev (`eth->napi_dev`) purely to host threaded NAPI instances for hardware queues.
- Child DT nodes with compatible `"airoha,eth-mac"` become separate `struct net_device` instances backed by shared FE/QDMA state.
- Supports hardware QoS/rate limiting through TC offload:
  - ETS maps to channel scheduler mode/weights.
  - HTB leaf queues allocate extra TX queues and program egress token buckets.
  - ingress `matchall police` programs RX token-bucket metering.
- DSA integration is explicit: RX can attach `metadata_dst`, and TX can translate Mediatek DSA tags into DMA metadata.

Risks:
- `airoha_qdma_init_qos_stats()` appears to configure the second counter by writing `REG_CNTR_CFG(i << 1)` again instead of the `+ 1` slot, which would misprogram QoS statistics if intentional indexing is wrong.
- `airoha_dev_select_queue()` uses `(skb->priority - 1) % AIROHA_NUM_QOS_QUEUES`; priority `0` will map unexpectedly rather than naturally to queue 0.
- RX GDM-port decoding in `airoha_qdma_get_gdm_port()` relies on hard-coded source-port ranges (`0x10...0x14`, `0x2...0x4`), making the mapping brittle if hardware encoding varies.
- Error cleanup is mostly software-side ring teardown; visible code does not show a strong hardware quiesce step before all queue cleanup paths.
- Several hardware configuration paths are dense sequences of magic constants and `FIELD_PREP()` calls; maintainability depends heavily on the unseen register header.

Study notes:
- The file is easiest to read in layers: FE init -> QDMA RX/TX rings -> IRQ/NAPI -> netdev ops -> TC offload -> probe/SoC tables.
- The RX/TX queue code is modern kernel style: page_pool on RX, NAPI-based completions, per-queue locks on TX, and ethtool/TC integration.
- Because many key types/macros live in unseen headers, the most useful local anchors are function families (`airoha_fe_*`, `airoha_qdma_*`, `airoha_dev_*`) and the SoC ops tables near the end.
