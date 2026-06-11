## `sources/bpf-next/drivers/net/ethernet/realtek/rtase/rtase_main.c`
- Purpose: full PCI `net_device` driver for Realtek RTL90xx automotive-switch GMAC exposure over PCIe. It manages descriptor rings, DMA, interrupts/NAPI, basic ethtool support, PM suspend/resume, and TX QoS CBS.
- Important symbols: `rtase_pci_tbl` binds PCI ID `0x906A`; MMIO helpers `rtase_w8/w16/w32` and `rtase_r8/r16/r32`; ring lifecycle via `rtase_alloc_desc()`, `rtase_init_ring()`, `rtase_tx_desc_init()`, `rtase_rx_desc_init()`, `rtase_tx_clear()`, `rtase_rx_clear()`; data paths `rtase_start_xmit()`, `tx_handler()`, `rx_handler()`; hardware sequencing `rtase_hw_config()`, `rtase_hw_start()`, `rtase_hw_reset()`; probe/remove path `rtase_init_one()` / `rtase_remove_one()`.
- Dependencies/configuration: heavily uses PCI DMA, page-pool RX allocation, NAPI, Linux netdev queues, VLAN/checksum/TSO offloads, TC CBS (`TC_SETUP_QDISC_CBS`), and tally counters DMA’d into `struct rtase_counters`. Almost all hardware constants and private structs come from `rtase.h`.
- Integration role: exports `net_device_ops`, `ethtool_ops`, MSI-X/MSI setup, and PM hooks. Queue-to-interrupt mapping is explicit: vector 0 handles RXQ0/TXQ0 plus TXQ4-7, vectors 1-3 handle per-queue RX/TX pairs.
- Risks/study notes: ring ownership transitions rely on explicit DMA and SMP barriers, so descriptor ordering is central to correctness. Open/error unwinding is uneven: after `rtase_init_ring()` succeeds, some failure paths free descriptors without visibly tearing down RX/page-pool state. Resume/reset paths rebuild rings and rebind NAPI, so this file is the main place to study lifetime bugs and queue recovery behavior.

## `sources/bpf-next/drivers/net/ethernet/renesas/Kconfig`
- Purpose: Kconfig menu for Renesas Ethernet drivers under `NET_VENDOR_RENESAS`.
- Important symbols: `SH_ETH`, `RAVB`, `RENESAS_ETHER_SWITCH`, `RENESAS_GEN4_PTP`, `RTSN`.
- Dependencies/configuration: expresses architecture and time-sync requirements. `RAVB` depends on `PTP_1588_CLOCK_OPTIONAL`; switch/TSN drivers require `PTP_1588_CLOCK`; several drivers select `CRC32`, `MII`, PHY helpers, and page-pool/PTP pieces.
- Integration role: controls which objects in the local Makefile build and which support libraries are pulled in automatically.
- Risks/study notes: `RENESAS_GEN4_PTP` is both selectable directly and selected by other drivers, so feature visibility and symbol layering matter when tracing build combinations.

## `sources/bpf-next/drivers/net/ethernet/renesas/Makefile`
- Purpose: build wiring for Renesas Ethernet drivers.
- Important symbols: `ravb-objs := ravb_main.o ravb_ptp.o`, `rswitch-objs := rswitch_main.o rswitch_l2.o`.
- Dependencies/configuration: object aggregation matches Kconfig symbols exactly; `rcar_gen4_ptp.o` is a standalone reusable helper object.
- Integration role: shows composition boundaries. `ravb` is split into MAC/DMA driver plus PTP helper; `rswitch` has a distinct L2 offload companion.
- Risks/study notes: the Makefile is a quick map of subsystem structure; notably `rswitch_main.o` is required to understand most switch datapath behavior but is not part of this work item.

## `sources/bpf-next/drivers/net/ethernet/renesas/ravb.h`
- Purpose: shared hardware ABI/header for the Renesas AVB/GbE driver family.
- Important symbols: large `enum ravb_reg` register map; per-register bit enums (`CCC_BIT`, `CSR_BIT`, `ECMR_BIT`, etc.); descriptor layouts `ravb_desc`, `ravb_rx_desc`, `ravb_ex_rx_desc`, `ravb_tx_desc`; queue IDs `RAVB_BE`/`RAVB_NC`; driver state structs `ravb_ptp`, `ravb_hw_info`, `ravb_rx_buffer`, `ravb_private`; MMIO helpers `ravb_read()`/`ravb_write()`.
- Dependencies/configuration: includes MDIO bitbang, PHY, PTP, page-pool, platform-device, and netdev types. `ravb_hw_info` is the main hardware-variant abstraction, carrying function pointers, feature masks, descriptor sizes, queue topology, and many per-generation capability flags.
- Integration role: forms the contract between `ravb_main.c` and `ravb_ptp.c`, and between generic code and SoC-specific behavior tables.
- Risks/study notes: descriptor and register definitions are ABI-sensitive and generation-specific; comments explicitly mark many fields as “R-Car Gen3 only” or “RZ/G2L only”. The file is the best starting point for understanding how one driver binary supports several MAC/DMA variants.

## `sources/bpf-next/drivers/net/ethernet/renesas/ravb_main.c`
- Purpose: main platform driver for Renesas Ethernet AVB / GbE MACs, covering DMA rings, RX/TX datapath, PHY/MDIO, interrupts, ethtool, runtime PM, WoL, and per-SoC feature variation.
- Important symbols: utility helpers `ravb_modify()`/`ravb_wait()`; opmode control `ravb_set_opmode()`; ring lifecycle `ravb_ring_init()`, `ravb_ring_format()`, `ravb_ring_free()`; variant receive paths `ravb_rx_gbeth()` and `ravb_rx_rcar()`; transmit path `ravb_start_xmit()`; IRQ/NAPI flow `ravb_interrupt()`, `ravb_multi_interrupt()`, `ravb_poll()`; PHY integration `ravb_phy_init()`/`ravb_adjust_link()`; hardware tables `ravb_gen2_hw_info`, `ravb_gen3_hw_info`, `ravb_gen4_hw_info`, `ravb_rzv2m_hw_info`, `gbeth_hw_info`; DT binding table `ravb_match_table`; lifecycle `ravb_probe()` / `ravb_remove()`.
- Dependencies/configuration: depends on DT instantiation, runtime PM, reset control, clocks, page-pool, `mdiobb`, PHYLIB, and optional PTP support via `ravb_ptp_*`. Feature behavior is funneled through `struct ravb_hw_info`.
- Integration role: this is the subsystem hub. It registers the netdev, creates NAPI contexts, requests IRQs, configures desc BAT, initializes MDIO, negotiates PHY mode, and delegates timestamping to `ravb_ptp.c`.
- Risks/study notes: there are multiple hardware personalities hidden behind one flow, so behavior differs materially between GbEth and AVB paths, especially checksum offload, descriptor size, queue count, and interrupt model. Recovery code (`ravb_tx_timeout_work()`, `ravb_set_ringparam()`, suspend/resume, WoL) is stateful and touches PM, PTP, DMA, and PHY in tight sequence, making lifetime/order bugs the main area to scrutinize.

## `sources/bpf-next/drivers/net/ethernet/renesas/ravb_ptp.c`
- Purpose: PTP clock implementation layered on the RAVB gPTP hardware block.
- Important symbols: low-level request helper `ravb_ptp_tcr_request()`; locked time helpers `ravb_ptp_time_read()`, `ravb_ptp_time_write()`, `ravb_ptp_update_compare()`; `ptp_clock_info` ops `ravb_ptp_adjfine()`, `ravb_ptp_adjtime()`, `ravb_ptp_gettime64()`, `ravb_ptp_settime64()`, `ravb_ptp_enable()`; event handling `ravb_ptp_interrupt()`; lifecycle `ravb_ptp_init()` / `ravb_ptp_stop()`.
- Dependencies/configuration: uses MMIO helpers from `ravb.h`, Linux PTP core, and the driver spinlock discipline. It supports one external timestamp input and one periodic output.
- Integration role: invoked from `ravb_main.c` during open/close, interrupt handling, and timestamp capability reporting. TX timestamp completion in `ravb_main.c` pairs with this timebase.
- Risks/study notes: many helpers require the caller to hold `priv->lock`; violating that contract would race multi-register timer operations. `ravb_ptp_init()` registers a PTP clock without visible `IS_ERR()` handling, so error propagation is weak compared with the rest of the driver. The compare-update logic has an explicit wraparound workaround worth remembering when debugging missed periodic events.

## `sources/bpf-next/drivers/net/ethernet/renesas/rcar_gen4_ptp.c`
- Purpose: standalone Renesas R-Car Gen4 gPTP clock driver exported for reuse by other drivers.
- Important symbols: private state `struct rcar_gen4_ptp_private`; PTP ops `rcar_gen4_ptp_adjfine()`, `rcar_gen4_ptp_adjtime()`, `rcar_gen4_ptp_gettime()`, `rcar_gen4_ptp_settime()`, `rcar_gen4_ptp_enable()`; helper `rcar_gen4_ptp_rate_to_increment()`; exported lifecycle/API `rcar_gen4_ptp_alloc()`, `rcar_gen4_ptp_register()`, `rcar_gen4_ptp_unregister()`, `rcar_gen4_ptp_clock_index()`, `rcar_gen4_ptp_gettime64()`.
- Dependencies/configuration: uses a dedicated register block and Linux PTP core; no ext-ts/per-out support is implemented (`enable` returns `-EOPNOTSUPP`).
- Integration role: supplies a reusable PHC abstraction for Gen4-capable Ethernet blocks such as the Renesas switch stack.
- Risks/study notes: time registers are split across several MMIO locations, so the lock is the only serialization for consistent snapshots/updates. The driver guards double registration with `initialized`, but otherwise assumes the caller owns resource lifetime and MMIO mapping validity.

## `sources/bpf-next/drivers/net/ethernet/renesas/rcar_gen4_ptp.h`
- Purpose: public API for the standalone Gen4 PTP helper.
- Important symbols: forward declaration of `struct rcar_gen4_ptp_private` and exported helpers for alloc/register/unregister/clock-index/time-read.
- Dependencies/configuration: the header itself is minimal and relies on includers already having kernel type declarations such as `struct platform_device`, `void __iomem`, and `struct timespec64`.
- Integration role: bridges the PTP helper into consumers like the Ethernet switch code.
- Risks/study notes: it is not self-contained; include ordering matters.

## `sources/bpf-next/drivers/net/ethernet/renesas/rswitch.h`
- Purpose: shared register/descriptor/state header for the Renesas Ethernet Switch driver family.
- Important symbols: fixed topology constants (`RSWITCH_NUM_PORTS`, queue sizes, buffer sizing); extensive register map in `enum rswitch_reg`; mode/bitfield macros for ETHA, GWCA, COMA, MFWD, and interrupt blocks; descriptor formats `rswitch_desc`, `rswitch_ts_desc`, `rswitch_ext_desc`, `rswitch_ext_ts_desc`; driver state structs `rswitch_etha`, `rswitch_gwca_queue`, `rswitch_gwca`, `rswitch_device`, `rswitch_private`; helper prototypes `is_rdev()` and `rswitch_modify()`.
- Dependencies/configuration: includes PHY/platform support and depends on the standalone `rcar_gen4_ptp.h`. L2 and timestamp datapaths are encoded directly into descriptor and register macros.
- Integration role: this is the ABI anchor for both the main switch driver and the L2 offload helper; it defines how per-port netdevs, gateway queues, timestamps, and the shared PHC fit together.
- Risks/study notes: the header is heavily hardware-specific and encodes many hard limits (`3` ports, `128` queues, hardcoded GWCA assumptions). It also contains TODO comments about hardcoded ETHA/GWCA settings, which suggests ongoing bring-up rather than fully generalized support.

## `sources/bpf-next/drivers/net/ethernet/renesas/rswitch_l2.c`
- Purpose: switchdev/bridge integration for hardware L2 learning and forwarding offload on Renesas switch ports.
- Important symbols: eligibility helper `rdev_for_l2_offload()`; register toggling `rswitch_change_l2_hw_offloading()`; recomputation entrypoints `rswitch_update_l2_offload()`, `rswitch_update_l2_hw_learning()`, `rswitch_update_l2_hw_forwarding()`, `rswitch_update_offload_brdev()`; bridge/STP/ageing handlers `rswitch_port_update_brdev()`, `rswitch_port_update_stp_state()`, `rswitch_update_ageing_time()`; notifier callbacks for netdevice and switchdev events; registration helpers `rswitch_register_notifiers()` / `rswitch_unregister_notifiers()`.
- Dependencies/configuration: depends on bridge upper notifications, switchdev attribute plumbing, and register definitions from `rswitch.h`, especially `FWPC0`, `FWPC2`, and `FWMACAGC`.
- Integration role: translates Linux bridge membership and STP state into hardware MAC learning and forwarding masks. Offload is only activated when multiple rswitch ports share the same bridge and are marked open.
- Risks/study notes: object add/delete offload is explicitly unsupported, so this file handles control-plane state but not full FDB/VLAN offload. The `rswitch_update_offload_brdev()` logging branch compares `offload_brdev == priv->offload_brdev` before calling `netdev_name()` on possibly `NULL` pointers, which is a visible robustness concern. Forwarding-mask updates also intentionally include self-port exclusion, so that logic is key when validating bridge behavior.

## `sources/bpf-next/drivers/net/ethernet/renesas/rswitch_l2.h`
- Purpose: small public interface for rswitch L2 offload support.
- Important symbols: `rswitch_update_l2_offload()`, `rswitch_register_notifiers()`, `rswitch_unregister_notifiers()`.
- Dependencies/configuration: depends on `struct rswitch_private` from `rswitch.h`.
- Integration role: lets the main switch driver trigger L2 recomputation and own notifier lifecycle without duplicating switchdev plumbing.
- Risks/study notes: the header is intentionally thin; behavior is entirely in `rswitch_l2.c`, so this file mainly marks subsystem boundaries.
