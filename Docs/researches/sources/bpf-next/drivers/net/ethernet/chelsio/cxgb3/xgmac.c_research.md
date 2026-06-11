# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/xgmac.c

Source group: `group-002432-dd1cae791caa`
Grouped report: `Docs/researches/groups/group-002432-dd1cae791caa_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/xgmac.c`
- Provides CXGB3 MAC/XGMAC control: XAUI SERDES reset, PCS reset, MAC reset, address filtering, RX mode, MTU/FIFO tuning, speed/duplex/flow-control programming, enable/disable, watchdog recovery, and RMON stats accumulation.
- Important symbols are `t3_mac_reset()`, `t3b2_mac_reset()`, `t3_mac_set_rx_mode()`, `t3_mac_set_mtu()`, `t3_mac_enable()/disable()`, `t3b2_mac_watchdog_task()`, and `t3_mac_update_stats()`. Address filtering splits between 8 exact-match slots and a 64-bit multicast hash derived by `hash_hw_addr()`.
- Dependencies are low-level register helpers from `common.h`/`regs.h`, Linux `net_device` multicast iteration, and adapter revision helpers like `uses_xaui()`/`is_10G()`. Risks/study notes: behavior is heavily silicon-revision-specific, live MTU changes drain RX FIFO and temporarily alter RX config, and watchdog/reset paths use hardware sequencing and timing delays that are hard to reason about without hardware docs.
