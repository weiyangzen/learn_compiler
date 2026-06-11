# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_mqprio.c

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_mqprio.c`
- Purpose: implements `mqprio` hardware offload by creating per-TC scheduler classes, allocating ETHOFLD software/hardware queues, binding flowc contexts to classes, and reconfiguring netdev queue mapping.
- Important symbols: `cxgb4_mqprio_validate()` enforces full hardware offload, channel mode, BW-rate shaping, non-overlapping queue ranges, and link-rate limits; `cxgb4_mqprio_alloc_hw_resources()/free_hw_resources()` manage adapter-wide ETHOFLD RX/TXQ infrastructure with refcounting; `cxgb4_mqprio_alloc_tc()/free_tc()` manage per-port scheduler classes; `cxgb4_mqprio_enable_offload()/disable_offload()` allocate EOTIDs, `sge_eosw_txq`, class bindings, and netdev TC queue layout; top-level API is `cxgb4_setup_tc_mqprio()`.
- Dependencies: scheduler subsystem, `tid_info` EOTID bitmap helpers from `cxgb4_uld.h`, SGE queue alloc/free functions, IRQ/MSI-X helpers, netdev TC helpers (`netdev_set_num_tc`, `netdev_set_tc_queue`, `netif_set_real_num_tx_queues`).
- Integration role: ties Linux mqprio shaping into Chelsio ETHOFLD transport by redirecting selected traffic classes onto special Tx queues with flow-control completions.
- Risks: offload reconfiguration forces interface traffic quiesce by stopping carrier/queues rather than doing a fully live migration; cleanup paths are deep and stateful; EOTID/class binding waits on completions and can timeout; queue count zero has special meaning (fallback to normal NIC queues) and is easy to misread.
- Study notes: there are two layers of queues here: adapter-wide ETHOFLD hardware queues and per-port software Tx queues keyed by EOTID.
