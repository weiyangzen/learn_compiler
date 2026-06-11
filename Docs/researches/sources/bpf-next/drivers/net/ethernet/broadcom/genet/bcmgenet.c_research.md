# Research: sources/bpf-next/drivers/net/ethernet/broadcom/genet/bcmgenet.c

Source group: `group-002418-06c08590ed7e`
Grouped report: `Docs/researches/groups/group-002418-06c08590ed7e_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/genet/bcmgenet.c`
- Purpose: main Broadcom GENET MAC driver implementation. It owns version-dependent register layout selection, DMA ring setup/teardown, NAPI TX/RX paths, ethtool operations, RX flow classification/HFB programming, power management, probe/remove, and suspend/resume.
- Important symbols/configuration: `bcmgenet_{readl,writel}` handle MIPS big-endian MMIO semantics; `bcmgenet_dma_regs*` and `genet_dma_ring_regs*` are runtime-selected register maps; `bcmgenet_hw_params_v1..v4` define queue counts, descriptor geometry, HFB capabilities, and offsets; `bcmgenet_ethtool_ops` and `bcmgenet_netdev_ops` expose user/kernel interfaces; `bcmgenet_set_hw_params()` validates detected core revision and configures runtime tables/flags.
- DMA/data path: TX uses per-ring `bcmgenet_tx_ring`, `enet_cb`, and producer/consumer indices with TSB insertion for checksum offload (`bcmgenet_add_tsb()`); RX uses fixed 2 KB buffers, 64-byte receive status blocks, refill-on-consume (`bcmgenet_rx_refill()`), GRO delivery, and optional DIM-based adaptive coalescing.
- Filtering/statistics: HFB/rxnfc support is implemented via `bcmgenet_hfb_*`, with explicit mask validation and hardware queue mapping; statistics combine rtnl counters, hardware MIB counters, misc registers, and per-queue software `u64_stats`.
- Dependencies: Linux netdev/NAPI/ethtool/libphy/DMA/clk/PM APIs; register constants and helpers from `bcmgenet.h`; PHY/WoL helpers implemented in `bcmmii.c` and `bcmgenet_wol.c`.
- Integration role: central glue layer between platform discovery (`of_device_id`, ACPI IDs), GENET hardware variants, libphy state changes, DMA engines, and Linux networking control paths.
- Risks: heavy version branching means offset/feature mismatches are easy to introduce; DMA ring math and CB pointer rewinding are hot-path correctness points; RX parsing assumes 64-byte status block plus 2-byte alignment offset; suspend/WoL resume paths have several partial-reinit branches; queue/interrupt state is split across spinlocks, NAPI state, and hardware masks.
- Study notes: trace `bcmgenet_probe() -> bcmgenet_open() -> bcmgenet_init_dma() -> bcmgenet_netif_start()` for bring-up, then `bcmgenet_xmit()` and `bcmgenet_desc_rx()` for steady-state packet flow, and finally `bcmgenet_suspend()/resume()` for the most stateful control path.
