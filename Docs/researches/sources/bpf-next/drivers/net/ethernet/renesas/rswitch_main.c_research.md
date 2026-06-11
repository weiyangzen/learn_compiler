# Research: sources/bpf-next/drivers/net/ethernet/renesas/rswitch_main.c

Source group: `group-002633-ae21202c2363`
Grouped report: `Docs/researches/groups/group-002633-ae21202c2363_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/rswitch_main.c`
- Purpose: main Renesas R-Switch-2 Ethernet switch driver. It owns switch-wide init/reset, per-port netdev creation, GWCA DMA queue management, ETHA/RMAC link setup, IRQ/NAPI handling, PHY/MDIO/SerDes plumbing, and PTP timestamp integration.
- Important symbols/configuration: `rswitch_reg_wait()`/`rswitch_modify()` are the low-level register helpers; `rswitch_init()` and `renesas_eth_sw_probe()` build the device; `rswitch_gwca_*` manages descriptor rings/IRQs; `rswitch_etha_*` manages MAC/MDIO/link mode; `rswitch_netdev_ops` exposes open/stop/xmit/hwtstamp hooks; SoC quirk table `rswitch_soc_no_speed_change` disables runtime speed changes on `r8a779f0 ES1.0`.
- Dependencies: relies on `rswitch.h`/`rswitch_l2.h` for register layout, queue/port macros, and L2 offload helpers; uses Linux DMA, NAPI, phylib, OF/MDIO, runtime PM, and `rcar_gen4_ptp_*` APIs for PHC support.
- Integration role: probe maps `"secure_base"`, allocates a shared `rswitch_private`, builds one `net_device` per possible port, initializes forwarding toward the GWCA CPU agent, registers IRQs, enables PTP, brings up ETHA/SerDes/PHY, then registers enabled ports as `tsn%d`.
- Risks: queue handling is complex and split across RX/TX/TS rings with explicit DMA barriers and link-fix descriptors, so descriptor state bugs are high-impact; halt path (`rswitch_gwca_halt()`) is the fallback for refill/format failures, meaning allocation pressure can take the whole switch offline; error unwinding is long and cross-cuts global/per-port state.
- Study notes: read in this order: `renesas_eth_sw_probe()` -> `rswitch_init()` -> `rswitch_device_alloc()` -> `rswitch_gwca_hw_init()` -> `rswitch_open()/rswitch_start_xmit()/rswitch_poll()` -> `rswitch_adjust_link()`.
