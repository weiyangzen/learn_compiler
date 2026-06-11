# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-drv.c

Source group: `group-002388-0b655c36c64b`
Grouped report: `Docs/researches/groups/group-002388-0b655c36c64b_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-drv.c`
- Purpose: top-level netdev driver logic. It owns open/close, memory/channel allocation, NAPI/IRQ/timer/workqueue orchestration, TX/RX polling, feature negotiation, restart/power transitions, statistics exposure, and ECC interrupt policy.
- Important symbols/config:
  - Netdev ops: `xgbe_netdev_ops`, returned by `xgbe_get_netdev_ops`.
  - Lifecycle: `xgbe_open`, `xgbe_close`, `xgbe_start`, `xgbe_stop`, `xgbe_restart_dev`, `xgbe_full_restart_dev`, `xgbe_powerdown`, `xgbe_powerup`.
  - Queue memory/channel setup: `xgbe_alloc_channels`, `xgbe_alloc_memory`, `xgbe_free_memory`.
  - IRQ/NAPI: `xgbe_request_irqs`, `xgbe_isr`, `xgbe_dma_isr`, `xgbe_one_poll`, `xgbe_all_poll`.
  - Data path helpers: `xgbe_xmit`, `xgbe_tx_poll`, `xgbe_rx_poll`, `xgbe_rx_refresh`, `xgbe_create_skb`.
  - Feature and control plumbing: `xgbe_set_features`, `xgbe_fix_features`, `xgbe_setup_tc`, VLAN add/kill, VXLAN tunnel callbacks, `xgbe_get_all_hw_features`.
  - ECC policy knobs: module params `ecc_sec_*`, `ecc_ded_*` and handlers `xgbe_ecc_*`.
- Dependencies:
  - Linux net/core APIs: NAPI, workqueues, timers, IRQ management, queue selection, VLAN/VXLAN helpers, ethtool/netdev feature model.
  - Lower-layer callback tables `hw_if`, `desc_if`, `phy_if`, `i2c_if`.
  - Hardware feature registers decoded through `xgbe-common.h`.
- Integration role:
  - This is the control-plane coordinator. It sequences memory allocation, hardware initialization, PHY bring-up, interrupt strategy, and feature changes around the lower-level hardware routines.
  - It also converts descriptor/status data back into skb delivery and netdev statistics.
- Risks:
  - Concurrency is the main complexity: interrupts, NAPI, timers, workqueues, restart work, and rtnl paths all touch shared state.
  - `xgbe_tx_poll` has a deliberate link-down force-clean path; correctness depends on distinguishing abandoned descriptors from transmitted ones.
  - Restart/powerdown flows must keep NAPI, IRQs, timers, and hardware state in lockstep to avoid reentrancy or stale interrupts.
  - Feature toggles such as RXCSUM/VXLAN/SPH may trigger restarts and reprogram multiple subsystems at once.
- Study notes:
  - Follow the runtime path in order: `ndo_open` -> `xgbe_alloc_memory` -> `xgbe_start` -> NAPI/IRQ -> `xgbe_xmit` / `xgbe_rx_poll`.
  - `xgbe_get_all_hw_features` is the best summary of what the hardware advertises and which later branches depend on those capability bits.
