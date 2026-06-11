## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_main.c`
- Purpose: core TSNEP netdev driver for Engleder TSN endpoint MAC. It owns probe/remove, PHY/MDIO hookup, queue/IRQ/NAPI lifecycle, TX/RX ring management, stats, multicast filtering, MAC address programming, XDP/XSK entry points, and net_device ops.
- Important symbols/config: RX buffer geometry (`TSNEP_RX_OFFSET`, `TSNEP_HEADROOM`, `TSNEP_MAX_RX_BUF_SIZE`, `TSNEP_XSK_RX_BUF_SIZE`), DMA address split helpers, IRQ coalescing (`TSNEP_COALESCE_USECS_*`), TX entry type bitfield (`TSNEP_TX_TYPE_*`), and XDP status bits (`TSNEP_XDP_TX`, `TSNEP_XDP_REDIRECT`).
- Dependencies: heavily coupled to `tsnep.h`/`tsnep_hw.h` register layouts and struct definitions; uses PHYLIB, MDIO, page_pool, NAPI, XDP core, AF_XDP (`xsk_*`), PTP hooks, TAPRIO/TC hooks, and RXNFC helpers provided by sibling TSNEP files.
- Integration role: `tsnep_probe()` builds `net_device`, discovers queue count from `ECM_TYPE`, initializes MAC/MDIO/PHY/PTP/TC/RXNFC, advertises features (`NETIF_F_SG`, loopback, XDP feature flags), and registers the netdev. `tsnep_netdev_open()`/`close()` orchestrate queue/ring open/close, PHY start/stop, IRQ masking, and NAPI enablement.
- TX path study notes: descriptors are allocated in coherent pages, linked as a ring, and activated by writing owner/user flags last after `dma_wmb()`. Normal SKB TX, XDP_TX/NDO_XMIT, and AF_XDP zero-copy all reuse the same ring with separate type tags and cleanup paths. Queue stop/wake thresholds intentionally reserve `MAX_SKB_FRAGS + 1` slots for the slow path.
- RX path study notes: page-pool mode and XSK zero-copy mode are both supported. Refill logic can reuse the just-consumed buffer to avoid ring starvation. RX timestamps are delivered via inline metadata stored before packet data. XDP_PASS falls through to SKB build; XDP_TX and XDP_REDIRECT are flushed after polling.
- Risks: descriptor ownership/user-flag logic is subtle and hardware-specific; wrong ordering breaks completion detection. RX/XSK reopen/disable paths rely on careful state transitions while NAPI/IRQs are quiesced. Several loops poll hardware state with long timeouts; failures degrade availability rather than being silently ignored. `tsnep_mac_set_address()` casts raw MAC bytes to `u32/u16`, so alignment/endian assumptions are embedded in register programming.

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_ptp.c`
- Purpose: TSNEP PTP/PHC support and netdev hardware timestamp configuration.
- Important symbols: `tsnep_get_system_time()` provides a stable 64-bit read by rereading the high dword; `tsnep_ptp_hwtstamp_get/set()` expose RX/TX timestamp policy; `tsnep_ptp_adjfine/adjtime/gettimex64/settime64/getcyclesx64()` implement `ptp_clock_info`.
- Dependencies: uses TSNEP system-time/counter registers, `ptp_clock_register()`, kernel hwtstamp config types, and `adapter->hwtstamp_config` consumed by the main RX/TX paths.
- Integration role: `tsnep_ptp_init()` seeds default `HWTSTAMP_FILTER_NONE`/`HWTSTAMP_TX_OFF`, registers the PHC, and stores callbacks in `adapter->ptp_clock_info`; cleanup unregisters it.
- Risks/study notes: fine-adjust math assumes 8 ns hardware clock cycles and encodes a signed fractional rate offset into `ECM_CLOCK_RATE`. Time writes require the documented “high buffered, low commits” ordering and are serialized with `ptp_lock`. RX filter policy is intentionally collapsed to `HWTSTAMP_FILTER_ALL` for many request types rather than preserving exact protocol selectivity.

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_rxnfc.c`
- Purpose: ethtool RX classification support for TSNEP, limited to EtherType-to-queue steering rules backed by hardware assignment registers.
- Important symbols: `tsnep_rxnfc_rule` list management via `tsnep_get_rule()`, `tsnep_add_rule()`, `tsnep_delete_rule()`; rule programming through `tsnep_enable_rule()`/`tsnep_disable_rule()`.
- Dependencies: relies on `adapter->rxnfc_rules`, `adapter->rxnfc_lock`, and TSNEP RX assignment registers/macros from `tsnep.h`.
- Integration role: main driver initializes hardware rule slots with `tsnep_rxnfc_init()`, exposes add/get/delete/all paths through ethtool code elsewhere, and flushes all installed rules during cleanup.
- Risks/study notes: feature scope is intentionally narrow. Only `ETHER_FLOW` with full EtherType mask is accepted; duplicate filters at different locations are rejected. Hardware is programmed before list insertion on add, and disabled before list removal on delete, so ordering is explicit and lock-protected.

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_selftests.c`
- Purpose: offline ethtool self-tests focused on TSNEP gate-control/TAPRIO hardware behavior rather than datapath traffic.
- Important symbols: test enum/string table, gate-control helpers (`enable_gc_timeout`, `gc_delayed_enable`, `check_gate`), and TAPRIO scenario runners (`tsnep_test_taprio`, `tsnep_test_taprio_change`, `tsnep_test_taprio_extension`).
- Dependencies: depends on TSNEP PTP time reads, TSNEP TC programming (`tsnep_tc_setup()`), and hardware gate-control registers/GCL state stored in `adapter->gcl`.
- Integration role: `tsnep_ethtool_get_test_count/strings/self_test()` plug into ethtool self-test reporting and mark failures via `ETH_TEST_FL_FAILED`.
- Risks/study notes: tests are timing-sensitive and hardware-stateful. They deliberately spin across many timing offsets and compare live gate register state against software reconstruction of expected GCL transitions. No online tests are provided; non-offline invocation just returns zeros.

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_tc.c`
- Purpose: TSNEP traffic-control implementation, specifically TAPRIO offload and capability reporting for the hardware gate-control engine.
- Important symbols/config: `TSNEP_MAX_GCL_NUM` reserves one extra hardware slot for inserted transition operations. Core logic lives in `tsnep_validate_gcl()`, `tsnep_write_gcl()`, `tsnep_enable_gcl()`, `tsnep_extend_gcl()`, `tsnep_cut_gcl()`, and `tsnep_taprio()`.
- Dependencies: uses `struct tc_taprio_qopt_offload`, TSNEP GCL/register definitions, and `adapter->gate_control_lock`, `adapter->gcl[]`, `adapter->next_gcl`, `adapter->gate_control_active`.
- Integration role: `tsnep_tc_setup()` dispatches `TC_QUERY_CAPS` and `TC_SETUP_QDISC_TAPRIO`; init/cleanup set safe hardware defaults and disable active schedules when tearing down.
- Risks/study notes: transition logic is the interesting part. The driver computes a “change limit”, then either inserts an extra operation or cuts/extends the old cycle so the new list starts on a valid future boundary. Timeout/retry handling is built around `TSNEP_GC_ENABLE_TIMEOUT` to reject late enables. This file is the scheduling/control-plane half of the TSNEP TSN feature set.

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_xdp.c`
- Purpose: small control-plane shim for attaching an XDP program and enabling/disabling AF_XDP pools.
- Important symbols: `tsnep_xdp_setup_prog()` swaps `adapter->xdp_prog`; `tsnep_xdp_setup_pool()` dispatches to pool enable/disable; `tsnep_xdp_enable_pool()` validates queue pairing and DMA-maps the pool.
- Dependencies: depends on the queue/ring reconfiguration helpers implemented in `tsnep_main.c` (`tsnep_enable_xsk`, `tsnep_disable_xsk`) and AF_XDP DMA-map helpers.
- Integration role: wired into `.ndo_bpf` through `tsnep_netdev_bpf()` in the main file.
- Risks/study notes: queue IDs must be valid for both RX and TX, and only symmetric TX/RX queue pairs are accepted for XSK. Program replacement is lockless via `xchg()` and reference-counted via `bpf_prog_put()`.

## `sources/bpf-next/drivers/net/ethernet/ethoc.c`
- Purpose: OpenCores Ethernet MAC platform driver with simple BD-based RX/TX rings, MDIO/PHY management, NAPI polling, and ethtool ring/register support.
- Important symbols/config: register and descriptor bit definitions dominate the file; module param `buffer_size` controls coherent DMA fallback allocation. Private state is in `struct ethoc`, with descriptor access abstracted by `ethoc_read_bd()`/`ethoc_write_bd()`.
- Dependencies: uses platform resources, optional dedicated buffer-memory resource or coherent DMA allocation, MDIO/PHYLIB, NAPI, and basic ethtool ops.
- Integration role: `ethoc_probe()` allocates the netdev, maps I/O and memory, sizes TX/RX descriptor counts from available buffer RAM, registers an MDIO bus, attaches to PHY, sets netdev/ethtool ops, and registers the interface.
- Datapath notes: RX copies packet data from device memory into fresh SKBs, then re-arms the descriptor with `RX_BD_EMPTY`; TX copies SKB data into device memory, marks descriptor ready, and completion is harvested in NAPI. Queue fullness is tracked by software counters instead of ownership bits alone.
- Risks: the driver is copy-based, single-queue, and uses old-style `netdev->stats` updates. RX/TX interrupt handling relies on rechecking descriptors after ACK to avoid edge-loss races. `ethoc_change_mtu()` is unimplemented. Probe/remove mixes managed resources with manual `free_netdev()`/`mdiobus_free()`/clock handling, so unwind ordering is worth studying.

## `sources/bpf-next/drivers/net/ethernet/ezchip/Kconfig`
- Purpose: Kconfig menu for EZchip Ethernet drivers.
- Important configuration: `NET_VENDOR_EZCHIP` is the vendor umbrella; `EZCHIP_NPS_MANAGEMENT_ENET` is the only concrete driver here, tristate, requiring `OF_IRQ` and `HAS_IOMEM`.
- Integration role: exposes the NPS management Ethernet driver as a selectable kernel object.
- Study notes: help text explicitly says the device is simple, interrupt-driven, and has no DMA capability, which matches the FIFO-copy implementation in `nps_enet.c`.

## `sources/bpf-next/drivers/net/ethernet/ezchip/Makefile`
- Purpose: build glue for the EZchip subtree.
- Important configuration: `obj-$(CONFIG_EZCHIP_NPS_MANAGEMENT_ENET) += nps_enet.o`.
- Integration role: ties the single NPS management Ethernet source into Kbuild.
- Study notes: no composite objects or optional helpers; enablement is entirely via the one Kconfig symbol.

## `sources/bpf-next/drivers/net/ethernet/ezchip/nps_enet.c`
- Purpose: EZchip NPS management Ethernet driver using register FIFOs instead of DMA, with one outstanding TX frame, NAPI for RX/TX completion, and simple MAC/filter programming.
- Important symbols: `nps_enet_is_tx_pending()` reflects the one-frame TX model; RX helpers drain/read FIFO (`nps_enet_clean_rx_fifo`, `nps_enet_read_rx_fifo`); `nps_enet_rx_handler()`/`nps_enet_tx_handler()` do completion work; hardware bring-up is split across `nps_enet_hw_reset()` and `nps_enet_hw_enable_control()`.
- Dependencies: depends on `nps_enet.h` register layout and cached config fields, platform I/O resources, OF MAC address lookup, NAPI, and standard netdev helpers.
- Integration role: probe allocates a netdev, maps the register block, installs NAPI and netdev ops, and registers the device. Open/stop request/free a single IRQ and enable/disable the hardware datapath.
- Datapath notes: RX length/error state comes from `RX_CTL`; successful RX allocates an SKB and copies words out of the FIFO, handling alignment manually. TX copies the whole frame into a TX FIFO and sets `priv->tx_skb` until completion IRQ/NAPI consumes it.
- Risks: only one TX frame can be in flight, so queue management is intentionally coarse. Interrupt re-enable includes an explicit self-reschedule path to avoid losing TX edge interrupts while masked. MAC address updates are forbidden while running. Promiscuous mode toggles only DA/MC discard bits; multicast capability is otherwise minimal.

## `sources/bpf-next/drivers/net/ethernet/ezchip/nps_enet.h`
- Purpose: hardware contract for the EZchip NPS management Ethernet driver.
- Important symbols/config: default tuning values (`NPS_ENET_NAPI_POLL_WEIGHT`, max frame length, default MAC config values), register offsets, bit masks/shifts for TX/RX control and MAC config, and private state struct `nps_enet_priv`.
- Dependencies: consumed exclusively by `nps_enet.c`; uses big-endian MMIO accessors via `nps_enet_reg_set/get()`.
- Integration role: centralizes register semantics and cached config state (`ge_mac_cfg_2_value`, `ge_mac_cfg_3_value`) shared across mode-setting functions.
- Study notes: the accessors always use `ioread32be`/`iowrite32be`, so endianness is fixed at the driver boundary rather than runtime-configurable.

## `sources/bpf-next/drivers/net/ethernet/faraday/Kconfig`
- Purpose: Kconfig menu for Faraday Ethernet drivers.
- Important configuration: vendor umbrella `NET_VENDOR_FARADAY`; two drivers are exposed, `FTMAC100` and `FTGMAC100`. Both are blocked on 64-bit with `BROKEN`, and `FTGMAC100` selects `PHYLIB`, `FIXED_PHY`, optional `MDIO_ASPEED`, and `CRC32`.
- Integration role: controls compilation of Faraday 10/100 and gigabit MAC drivers.
- Study notes: the explicit `BROKEN` dependency on 64-bit is a visible portability warning for both Faraday drivers in this subset.

## `sources/bpf-next/drivers/net/ethernet/faraday/Makefile`
- Purpose: build glue for the Faraday subtree.
- Important configuration: `ftgmac100.o` is tied to `CONFIG_FTGMAC100`, `ftmac100.o` to `CONFIG_FTMAC100`.
- Integration role: simple Kbuild mapping from config symbols to objects.
- Study notes: no per-feature split objects; `ftgmac100.c` carries all major logic.

## `sources/bpf-next/drivers/net/ethernet/faraday/ftgmac100.c`
- Purpose: full-featured Faraday/Aspeed gigabit MAC driver with DMA descriptor rings, NAPI, PHY/MDIO or fixed-link/NCSI modes, pause/VLAN/checksum offloads, runtime ring resizing, and recovery/reset logic.
- Important symbols/config: queue bounds/defaults (`MIN/MAX/DEF_*_QUEUE_ENTRIES`), RX/TX thresholds, `struct ftgmac100` state, hardware bring-up/reset (`ftgmac100_reset_mac`, `ftgmac100_reset_and_config_mac`, `ftgmac100_init_hw`, `ftgmac100_start_hw`), ring helpers, and the reset work item.
- Dependencies: uses `ftgmac100.h` register/descriptor definitions, DMA API, PHYLIB/fixed PHY, optional NC-SI, device tree, optional MDIO child node, Aspeed clocks/reset controls, and workqueues.
- Integration role: probe chooses SoC variant from DT match data, sets descriptor end-of-ring masks, optionally registers MDIO, connects PHY/NCSI, configures clocks/resets, advertises offload features, and registers the netdev.
- Datapath notes: RX allocates SKBs per descriptor and falls back to a scratch DMA buffer when allocation fails. TX supports SG, checksum offload, and VLAN insertion across descriptor chains. NAPI polls both RX and TX completions and keeps itself alive while TX completions remain pending.
- Reset/recovery notes: the driver has a strong recovery path. AHB errors or TX timeouts schedule `reset_task`, which stops the stack under RTNL/PHY/MDIO locks, resets MAC state, frees DMA mappings, rebuilds rings, and restarts hardware. Ring size changes piggyback on the same reset machinery.
- Risks: locking/order is subtle, especially around `ftgmac100_adjust_link()` temporarily dropping the PHY lock to keep lock ordering compatible with reset. Aspeed-specific branches alter reset sequencing, descriptor EOR bits, clocks, and TM arbitration. Feature toggles and runtime ring resizing only fully apply after reset/restart when the interface is up.

## `sources/bpf-next/drivers/net/ethernet/faraday/ftgmac100.h`
- Purpose: register map, interrupt bits, MAC/PHY control bits, and DMA descriptor layout for FTGMAC100.
- Important symbols: all MMIO offsets, interrupt classes (`FTGMAC100_INT_BAD`, `FTGMAC100_INT_RXTX`, `FTGMAC100_INT_ALL`), MAC control bits, PHY control/data helpers, flow-control encoding, and the 16-byte-aligned TX/RX descriptor structs with their ownership/status fields.
- Dependencies: directly consumed by `ftgmac100.c`; defines the ABI between driver and hardware DMA engine.
- Integration role: enables the driver’s ring logic, checksum/VLAN offload interpretation, interrupt management, and SoC-specific EOR handling.
- Study notes: descriptor semantics are central. RX readiness is `FTGMAC100_RXDES0_RXPKT_RDY`; TX ownership is `FTGMAC100_TXDES0_TXDMA_OWN`; checksum/vlan status lives in descriptor word 1 on both paths. The file also exposes the AST2600-specific `FTGMAC100_TM_DEFAULT` workaround constant.
