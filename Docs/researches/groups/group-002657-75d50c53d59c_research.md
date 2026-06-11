## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_pci.c`
- Purpose: PCI transport glue for `stmmac`, turning matched PCI devices into `plat_stmmacenet_data` plus `stmmac_resources`, then handing off to core probe/remove.
- Important symbols: `struct stmmac_pci_info` abstracts per-device setup; `common_default_data()`, `stmmac_default_data()`, and `snps_gmac5_default_data()` populate platform defaults for older GMAC and GMAC5-class hardware.
- Configuration details: defaults include GMII PHY mode, DMA PBL settings, store-and-forward DMA, PMT, TSO, queue counts/schedulers, and AXI burst/OSR limits for GMAC5.
- Dependencies: Linux PCI managed APIs (`pcim_enable_device`, `pcim_iomap_region`), devm allocation, and core entry points like `stmmac_plat_dat_alloc()`, `stmmac_dvr_probe()`, `stmmac_pci_plat_suspend/resume`.
- Integration role: `stmmac_id_table` binds PCI IDs to setup profiles through `driver_data`; probe maps the first non-empty BAR, assigns IRQs, enables safety features, and passes everything to the common driver.
- Risks: BAR selection is “first non-zero BAR wins”, which assumes register layout is discoverable that way; probe hardcodes several queue/safety defaults and bus/PHY parameters, so board-specific quirks must be handled elsewhere.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_pcs.c`
- Purpose: integrated PCS implementation for phylink-managed SGMII/BASE-X link handling on stmmac hardware.
- Important symbols: `dwmac_integrated_pcs_ops` implements `pcs_inband_caps`, enable/disable, state readout, config, and AN restart; `stmmac_integrated_pcs_init()` allocates and wires `struct stmmac_pcs`.
- Link-state logic: BASE-X uses standard Clause 22-style advertisement/LPA decoding via `phylink_mii_c22_pcs_decode_state()`. Non-802.3z mode reads vendor RGSMII status bits for link, duplex, and 10/100/1000 speed.
- Dependencies: phylink PCS framework, MMIO register access, `dwmac_ctrl_ane()` from the header, and driver fields like `priv->hw->reverse_sgmii_enable` and `STMMAC_FLAG_SERDES_SUPPORTS_2500M`.
- Integration role: IRQ handler `stmmac_integrated_pcs_irq()` updates extra stats, logs AN/link events, and notifies phylink via `phylink_pcs_change()`. `get_phy_intf_sel()` maps phylink interface choice to MAC selector values.
- Risks: support for TBI/RTBI is inferred from `BMSR_ESTATEN`, so hardware advertising inconsistent extended-status behavior could misclassify capabilities. Non-802.3z state decoding depends on board-supplied `rgsmii_status_mask` and offsets being correct.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_pcs.h`
- Purpose: public PCS definitions used by the integrated PCS implementation and its callers.
- Important symbols: `struct stmmac_pcs_info` carries register offsets and masks; `struct stmmac_pcs` embeds `struct phylink_pcs` plus MMIO pointers and capability state.
- Register/configuration content: defines AN control register bits such as `GMAC_AN_CTRL_ANE`, `GMAC_AN_CTRL_RAN`, and `GMAC_AN_CTRL_SGMRAL`.
- Dependencies: phylink, slab/io helpers, and `common.h`; forward-declares `struct stmmac_priv`.
- Integration role: `phylink_pcs_to_stmmac_pcs()` is the core container conversion used throughout `stmmac_pcs.c`. Exported init/IRQ/interface-select prototypes connect PCS code into the main driver.
- Study note: `dwmac_ctrl_ane()` is inline and directly mutates MMIO state, so AN enable/restart semantics are centralized here rather than in the `.c` file.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_platform.c`
- Purpose: platform-bus glue and device-tree parsing for non-PCI stmmac deployments.
- Important symbols: `stmmac_probe_config_dt()` is the main DT parser; `stmmac_axi_setup()`, `stmmac_mtl_setup()`, `stmmac_mdio_setup()`, and `stmmac_get_platform_resources()` populate AXI/queue/MDIO/resource state.
- Configuration handled: PHY mode, MAC address, bus ID, FIFO depths, DMA burst knobs, AXI OSR/burst lengths, queue schedulers and per-queue routing/weights, clocks/resets, TSO, PMT, multicast/unicast filter sizing, max speed/MTU-related values.
- Dependencies: OF helpers, MDIO/PHY helpers, clock/reset frameworks, runtime PM, and common core hooks like `stmmac_dvr_probe/remove`, suspend/resume, and queue/IRQ constants from `stmmac.h`.
- Integration role: converts DT/platform resources into `plat_stmmacenet_data` and `stmmac_resources`, then hands control to `stmmac_pltfr_probe()`. Also provides PM ops and devm wrappers for easier wrapper-driver usage.
- Risks: many compatibility branches encode hardware generation behavior inline; mis-specified DT properties can silently fall back to defaults. `stmmac_mtl_setup()` requires child-node count to match queue count exactly, otherwise probe fails with `-EINVAL`.
- Study notes: MDIO creation preserves legacy “scan the bus if no explicit phy/fixed-link” behavior; IRQ discovery stops on first missing per-queue IRQ and leaves the rest zeroed; suspend/resume clock ordering matters because PTP ref clock and runtime PM are managed separately.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_platform.h`
- Purpose: declarations for platform/DT helpers and PM ops used by wrapper drivers and the core.
- Important symbols: `devm_stmmac_probe_config_dt()`, `stmmac_get_platform_resources()`, `stmmac_pltfr_probe()/remove()`, `stmmac_pltfr_pm_ops`, and `stmmac_pltfr_find_clk()`.
- Dependencies: `stmmac.h` for shared structures.
- Integration role: the inline `get_stmmac_bsp_priv()` gives wrapper/platform code access to `plat->bsp_priv` by walking `device -> net_device -> stmmac_priv`.
- Study note: this header is a thin facade; most semantics live in `stmmac_platform.c`.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_ptp.c`
- Purpose: PTP hardware clock control, adjustment, registration, and feature enablement for stmmac MACs.
- Important symbols: `stmmac_adjust_freq()`, `stmmac_adjust_time()`, `stmmac_get_time()`, `stmmac_set_time()`, `stmmac_enable()`, `stmmac_ptp_register()`, `stmmac_ptp_unregister()`, and exported clock-op templates `stmmac_ptp_clock_ops` / `dwmac1000_ptp_clock_ops`.
- Feature handling: supports addend-based frequency adjust, direct time set/get, flexible PPS/perout, external timestamp capture, and optional cross-timestamping through `plat->crosststamp`.
- Dependencies: PTP kernel framework, hardware helpers such as `stmmac_config_addend()`, `stmmac_adjust_systime()`, `stmmac_flex_pps_config()`, EST/TAS helpers, and lock/mutex primitives for safe concurrent register access.
- Integration role: hooks into the main driver through `priv->ptp_clock_ops`, `priv->ptpaddr`, DMA capability discovery (`pps_out_num`, `aux_snapshot_n`), and optional EST rescheduling when time is adjusted.
- Risks: `stmmac_adjust_time()` temporarily disables EST, recomputes basetime, and re-enables it; failures there leave timing features partly degraded. Perout start-time handling treats “past” times as offsets plus a safety margin, which is pragmatic but subtle.
- Study notes: GMAC4 CDC error adjustment is derived from PTP clock rate; auxiliary snapshot enable logic only permits one active channel at a time via `PTP_ACR_MASK`.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_ptp.h`
- Purpose: register map and public PTP declarations shared by the PTP implementation and other stmmac code.
- Important symbols: PTP register offsets (`PTP_TCR`, `PTP_SSIR`, `PTP_TAR`, `PTP_ACR`, etc.), timestamp control bits, auxiliary snapshot bits, and clock offset constants for XGMAC/GMAC4/GMAC3.
- Dependencies: forward declarations for `ptp_clock_info`, `ptp_clock_request`, and `stmmac_priv`.
- Integration role: declares `dwmac1000_ptp_enable()`, `dwmac1000_get_ptptime()`, `dwmac1000_timestamp_interrupt()`, plus the exported `ptp_clock_info` templates.
- Study note: this header is hardware-facing; it is the ABI layer between generic PTP code and MAC register programming.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_selftests.c`
- Purpose: offline ethtool selftest suite covering loopback, filters, offloads, schedulers, parser rules, and timestamped transmission behavior.
- Important symbols: packet builders `stmmac_test_get_udp_skb()` / `stmmac_test_get_arp_skb()`, core executor `__stmmac_test_loopback()`, many feature-specific test functions, and the `stmmac_selftests[]` manifest consumed by `stmmac_selftest_run()`.
- Test mechanics: injects crafted SKBs via `dev_direct_xmit()`, installs temporary `packet_type` handlers, validates magic/header fields, and toggles MAC or PHY loopback as required per test case.
- Dependencies: deep use of net/core facilities, VLAN APIs, PHY loopback, tc offload entry points (`stmmac_tc_setup_cls[_u32]`, `stmmac_tc_setup_etf`), RSS, ARP offload, MMC counters, XDP-unrelated RX/TX queue plumbing, and many driver capability flags.
- Integration role: exposes ethtool offline diagnostics and indirectly verifies hardware blocks like hash/perfect filters, RX parser, SA insertion/replacement, VLAN filters/insertion, L3/L4 classification, ARP offload, jumbo DMA paths, SPH, and TBS/ETF.
- Risks: tests mutate live device state aggressively: promiscuity, loopback modes, VLAN table entries, PHY settings, RSS disable/enable, RX queue stop/start, and scheduler state. Cleanup paths are present but complex; partial failures could leave transient state behind until reopen/reset.
- Study notes: packet IDs are global via `stmmac_test_next_id`; several “negative” tests rely on timeouts meaning success. HASH VLAN tests explicitly choose adjacent IDs to minimize false positives, acknowledging hardware hash collisions.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_tc.c`
- Purpose: hardware traffic-control offload implementation for u32 RX parser rules, L3/L4 flow filters, CBS, TAPRIO/EST/FPE, ETF/TBS, mqprio, and limited receive flow steering.
- Important symbols: `tc_init()`, `tc_setup_cls_u32()`, `tc_setup_cls()`, `tc_setup_cbs()`, `tc_setup_taprio()`, `tc_setup_etf()`, `tc_query_caps()`, and exported op tables `dwmac4_tc_ops` / `dwmac510_tc_ops`.
- RX parser path: `tc_fill_entry()` converts a single u32 key into one or two hardware entries depending on unaligned offset, with `tc_fill_all_pass_entry()` reserving the terminal pass-all rule.
- Flow classification path: `tc_add_flow()` parses basic/IPv4/port dissector keys and configures hardware L3/L4 filters; separate RFS-style helpers map VLAN priority and EthType (`LLDP`, `1588`) to RX traffic classes.
- Time-aware shaping path: `stmmac_calc_tas_basetime()` normalizes base time into the future; `tc_taprio_configure()` programs EST gate control list, base/cycle times, max SDU mapping, and FPE preemptible class mapping.
- Dependencies: net/sched offload APIs, `dwmac4.h`/`dwmac5.h`, hardware helpers such as `stmmac_rxp_config()`, `stmmac_config_l3_filter()`, `stmmac_config_cbs()`, `stmmac_est_configure()`, and many `priv->dma_cap` feature bits.
- Risks: many paths partially mutate software state before hardware programming succeeds; most have cleanup, but failure ordering matters. Flow offload is disabled when RSS is enabled, and some filters support only full masks or a very small number of entries.
- Study notes: `dwmac510_tc_ops` adds real mqprio/FPE-aware taprio support; `dwmac4_tc_ops` rejects those combinations via extack. CBS queue 0 is intentionally excluded because it is not AVB-capable.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_vlan.c`
- Purpose: MAC-side VLAN filtering, insertion-mode control, RX tag extraction, and hash/perfect-filter programming for stmmac variants.
- Important symbols: `vlan_add_hw_rx_fltr()`, `vlan_del_hw_rx_fltr()`, `vlan_restore_hw_rx_fltr()`, `vlan_update_hash()`, `vlan_enable()`, `vlan_rx_hw()`, `vlan_set_hw_mode()`, plus variant op tables `dwmac_vlan_ops`, `dwxlgmac2_vlan_ops`, `dwxgmac210_vlan_ops`.
- Hardware behavior: supports both single-filter hardware and extended indexed filter tables; hash mode and perfect-match mode are encoded through `VLAN_TAG`/`VLAN_TAG_DATA` programming.
- Dependencies: MMIO register access, `struct mac_device_info` contents like `num_vlan`, `vlan_filter`, `pcsr`, descriptor callbacks, and polling helper `readl_poll_timeout()`.
- Integration role: supplies `stmmac_vlan_ops` implementations chosen by MAC generation, and exposes `stmmac_get_num_vlan()` to derive filter-table size from `HW_FEATURE3`.
- Risks: add/delete ignores `proto` in the actual filter encoding, so CVLAN/SVLAN distinction is largely handled by mode bits rather than per-entry storage. Runtime programming is conditional on `netif_running()`, so software state may diverge from hardware until interface up/restore.
- Study notes: XGMAC variants must also toggle `XGMAC_PACKET_FILTER.VTFE`; regular DWMAC uses `VLAN_TAG` state alone. RX path only attaches `ETH_P_8021Q` tags from descriptors.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_vlan.h`
- Purpose: VLAN register definitions, bitfields, public op declarations, and hardware-capacity helper prototype.
- Important symbols: register offsets (`VLAN_TAG`, `VLAN_TAG_DATA`, `VLAN_HASH_TABLE`, `VLAN_INCL`, `HW_FEATURE3`) and control/data masks such as `VLAN_TAG_CTRL_EVLS_MASK`, `VLAN_TAG_DATA_VEN`, `VLAN_VTHM`.
- Dependencies: `linux/bitfield.h` and `dwxgmac2.h`.
- Integration role: provides the constants consumed by `stmmac_vlan.c` and other MAC-generation code.
- Study note: the header separates “MAC VLAN” register bits from “MAC VLAN Tag Control” bits, which matters because both live in the same register space but drive different modes.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_xdp.c`
- Purpose: minimal XDP/AF_XDP integration for stmmac, covering XSK pool setup/teardown and BPF program attach/detach.
- Important symbols: `stmmac_xdp_setup_pool()`, `stmmac_xdp_enable_pool()`, `stmmac_xdp_disable_pool()`, and `stmmac_xdp_set_prog()`.
- Dependencies: XDP socket driver APIs, queue/channel/NAPI helpers from the driver core, DMA mapping helpers, and XDP open/release helpers not shown here (`stmmac_xdp_open()`, `stmmac_xdp_release()`, `stmmac_xsk_wakeup()`).
- Integration role: enables zero-copy on a queue pair by DMA-mapping the XSK pool, switching that queue from separate RX/TX NAPI to combined `rxtx_napi`, and marking the queue bit in `af_xdp_zc_qps`.
- Risks: enabling/disabling a pool reconfigures queue/NAPI state live; ordering errors would be disruptive. XDP is rejected for jumbo MTUs, and RX SPH is forcibly disabled while XDP is active.
- Study notes: buffer-size check explicitly requires room for double-tagged Ethernet frames, reflecting the driver’s VLAN expectations even in zero-copy mode.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_xdp.h`
- Purpose: XDP-facing public declarations for the stmmac driver.
- Important symbols: `STMMAC_RX_DMA_ATTR` encodes DMA mapping attributes used for AF_XDP buffers; function prototypes expose pool setup and program install entry points.
- Dependencies: relies on shared `stmmac` types via includers rather than including them directly.
- Integration role: thin interface layer used by the main driver and XDP setup paths.
- Study note: the DMA attribute choice (`SKIP_CPU_SYNC | WEAK_ORDERING`) is important for zero-copy performance and correctness expectations.

## `sources/bpf-next/drivers/net/ethernet/sun/Kconfig`
- Purpose: Kconfig menu for Sun Ethernet drivers under `drivers/net/ethernet/sun`.
- Important symbols/configuration: top-level `NET_VENDOR_SUN` gate plus per-driver tristates like `HAPPYMEAL`, `SUNBMAC`, `SUNQE`, `SUNGEM`, `CASSINI`, `SUNVNET[_COMMON]`, `LDMVSW`, and `NIU`.
- Dependencies: architecture/bus constraints are encoded directly (`SUN3`, `SBUS`, `PCI`, `SUN_LDOMS`, `INET`), and some drivers `select CRC32` or `select SUNGEM_PHY`.
- Integration role: determines which objects in the sibling `Makefile` are built, and whether they are built-in or modules.
- Risks/study notes: this is straightforward configuration metadata; the only notable behavior is that `NET_VENDOR_SUN` is a menu gate and does not itself build code.

## `sources/bpf-next/drivers/net/ethernet/sun/Makefile`
- Purpose: object list for Sun network drivers keyed off Kconfig symbols.
- Important symbols/configuration: `obj-$(CONFIG_...)` lines map each enabled driver to its module/object, e.g. `sunhme.o`, `cassini.o`, `niu.o`.
- Dependencies: directly coupled to symbol names from `sun/Kconfig`.
- Integration role: standard kernel build glue; no logic beyond object selection.
- Study note: `SUNVNET_COMMON` is split into a shared object plus dependent `sunvnet.o` / `ldmvsw.o`, matching the Kconfig layering.
