# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_netdev.c

Source group: `group-002401-20a2b5cea9bb`
Grouped report: `Docs/researches/groups/group-002401-20a2b5cea9bb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_netdev.c`
- Purpose: main netdevice lifecycle and data-plane orchestration. It allocates/free rings and page pools, wires NAPI and IRQs, initializes VNICs/filters/RSS/TPA, manages periodic work and PHY retries, aggregates hardware stats, and implements `ndo_open`, `ndo_stop`, and `ndo_get_stats64`.
- Important symbols: open/close path `bnge_open_core()`/`bnge_close_core()`, core allocators `bnge_alloc_core()`, `bnge_alloc_rx_rings()`, `bnge_alloc_tx_rings()`, `bnge_alloc_nq_tree()`, chip bring-up `bnge_init_chip()`, service work `bnge_sp_task()`, stats helpers, L2 filter table logic, and `bnge_netdev_alloc()` registration path.
- Dependencies/integration: depends on almost every other file in the subset: HWRM setup from `bnge_hwrm_lib.*`, link handling from `bnge_link.*`, ring memory from `bnge_rmem.*`, resource sizing from `bnge_resc.*`, and descriptor/layout definitions from `bnge_netdev.h` and `bnge_hw_def.h`.
- Risks/study notes: lifecycle ordering is delicate: IRQs, NAPI, HWRM resources, ring buffers, and stats state must unwind in the reverse order. RX uses page-pool direct recycling with a separate head pool when needed. Filter and multicast programming mixes RCU/refcount logic with firmware objects. `bnge_promisc_ok()` currently always returns true, so promiscuous-mode gating is effectively a stub.
