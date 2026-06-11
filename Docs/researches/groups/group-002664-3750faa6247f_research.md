## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac.h`
- Purpose: private/public core header for the Synopsys XLGMAC driver; it defines ring/descriptor formats, driver-wide limits, hardware feature discovery structures, and the operation tables that other XLGMAC source files plug into.
- Important symbols: descriptor sizing (`XLGMAC_TX_DESC_CNT`, `XLGMAC_RX_DESC_CNT`, `XLGMAC_TX_MAX_DESC_NR`), register bit helpers (`XLGMAC_GET_REG_BITS*`, `XLGMAC_SET_REG_BITS*`), ring accessor `XLGMAC_GET_DESC_DATA`, and the main state objects `xlgmac_ring`, `xlgmac_channel`, `xlgmac_pdata`, `xlgmac_hw_ops`, `xlgmac_desc_ops`, `xlgmac_hw_features`.
- Dependencies/integration: pulls in DMA, netdev, workqueue, PHY, VLAN, bitops, and timecounter kernel APIs; function declarations at the end show this header is the common contract for probe/remove, netdev/ethtool ops, feature discovery, descriptor dumps, and hardware/descriptor backend initialization.
- Risks: heavy use of statement-expression macros and manual bitfield masking makes call-site type/endianness mistakes easy; `XLGMAC_GET_DESC_DATA` assumes descriptor counts are power-of-two ring sizes; several structs mix hot-path packet state, DMA bookkeeping, and saved partial-RX state, so lifecycle bugs would be hard to debug.
- Study notes: read this header as the driver map first, especially the split between policy/state in `xlgmac_pdata` and hardware-specific behavior in `hw_ops`/`desc_ops`; RSS support, per-channel IRQ layout, and feature flags are all surfaced here.

## `sources/bpf-next/drivers/net/ethernet/tehuti/Kconfig`
- Purpose: Kconfig menu for Tehuti PCI Ethernet drivers.
- Important symbols: `NET_VENDOR_TEHUTI` gates the submenu; `TEHUTI` enables the legacy `tehuti` 10G driver; `TEHUTI_TN40` enables the newer TN40xx driver.
- Dependencies/integration: `TEHUTI_TN40` selects `PAGE_POOL`, `FW_LOADER`, and `PHYLINK`, which matches the newer implementation style in `tn40.c`; both drivers depend on PCI.
- Risks: both legacy and TN40xx drivers can be enabled independently, so research/build work needs to track which code path a platform actually uses.
- Study notes: this file is the quickest way to separate the old monolithic `tehuti.c` driver from the newer split `tn40*.c` implementation.

## `sources/bpf-next/drivers/net/ethernet/tehuti/Makefile`
- Purpose: build wiring for the Tehuti driver directory.
- Important symbols: `obj-$(CONFIG_TEHUTI) += tehuti.o`; `obj-$(CONFIG_TEHUTI_TN40) += tn40xx.o`; `tn40xx-y := tn40.o tn40_mdio.o tn40_phy.o`.
- Dependencies/integration: confirms the legacy driver is a single compilation unit, while TN40xx is intentionally split into core datapath, MDIO bus setup, and PHY/phylink glue.
- Risks: no shared helper object exists between legacy and TN40xx paths, so duplicated hardware knowledge across files is expected rather than accidental.
- Study notes: use this file to understand link-time composition before chasing symbols across the Tehuti subtree.

## `sources/bpf-next/drivers/net/ethernet/tehuti/tehuti.c`
- Purpose: legacy Tehuti PCI 10G NIC driver implementing probe/remove, firmware loading, register reset/startup, RX/TX FIFO management, NAPI/IRQ handling, VLAN filtering, multicast configuration, and ethtool hooks.
- Important symbols: PCI entrypoints `bdx_probe`/`bdx_remove`; runtime open/close `bdx_open`/`bdx_close`; ring plumbing `bdx_fifo_init`, `bdx_rx_init`, `bdx_rx_alloc_skbs`, `bdx_rx_receive`, `bdx_tx_init`, `bdx_tx_transmit`, `bdx_tx_cleanup`; firmware path `bdx_fw_load`; netdev/ethtool registration via `bdx_netdev_ops` and `bdx_set_ethtool_ops`.
- Dependencies/integration: depends entirely on `tehuti.h` for descriptors/registers/macros; uses PCI DMA APIs, request_firmware, NAPI, VLAN HW accel, and legacy `ndo_siocdevprivate` raw-register access.
- Risks: the datapath is fully hand-rolled around coherent FIFOs plus explicit wrap-copy logic, so boundary bugs are plausible; firmware is injected through TX descriptors and synchronized with a device semaphore; `bdx_siocdevprivate` exposes privileged raw MMIO reads/writes; reset/open paths are invasive and restart the device on MTU/ring changes.
- Study notes: the long opening comments accurately describe the hardware contract; follow RXF/RXD and TXD/TXF pairs together with `rxdb`/`txdb` ownership rules, because most later code is bookkeeping around that model.

## `sources/bpf-next/drivers/net/ethernet/tehuti/tehuti.h`
- Purpose: private ABI for the legacy `tehuti.c` driver, including compile-time feature switches, register map, descriptor layouts, FIFO/DB structures, and debug/assertion macros.
- Important symbols: build switches `BDX_TSO`, `BDX_LLTX`, `BDX_DELAY_WPTR`, optional `BDX_MSI`; core structs `bdx_priv`, `fifo`, `rxdb`, `txdb`, `rxf_desc`, `rxd_desc`, `txd_desc`; register helpers `READ_REG`/`WRITE_REG`; interrupt masks like `IR_RUN`; coalescing helpers `INT_REG_VAL`.
- Dependencies/integration: included by the legacy driver only in the visible subset; wraps endian conversion, DMA address slicing, VLAN/IP/TCP headers, and PCI register offsets into a single header.
- Risks: many macros embed assumptions about local variable names or calling context (`BDX_MAX_TX_LEVEL` depends on `priv` in scope); register offsets extend up to `0x7000` while `BDX_REGS_SIZE` is only `0x1000`, so that constant is not a full hardware address-space model; `BDX_ASSERT` is `BUG_ON`, so mistakes are fatal in-kernel.
- Study notes: this file is the hardware glossary for `tehuti.c`; reading the descriptor field extractors and IRQ masks first makes the main datapath much easier to decode.

## `sources/bpf-next/drivers/net/ethernet/tehuti/tn40.c`
- Purpose: newer TN40xx PCI driver with page-pool RX, phylink-based link management, split MDIO/PHY helpers, firmware loading, NAPI IRQ handling, and TX/RX ring management.
- Important symbols: lifecycle `tn40_probe`, `tn40_remove`, `tn40_open`, `tn40_close`, `tn40_start`, `tn40_stop`; RX/TX ring code `tn40_create_rx_ring`, `tn40_rx_alloc_buffers`, `tn40_rx_receive`, `tn40_create_tx_ring`, `tn40_start_xmit`, `tn40_tx_cleanup`; hardware control `tn40_hw_reset`, `tn40_sw_reset`, `tn40_hw_start`, `tn40_set_link_speed`, `tn40_fw_load`; exported ops tables `tn40_netdev_ops`, `tn40_ethtool_ops`, `tn40_stat_ops`.
- Dependencies/integration: builds with `tn40_mdio.c` and `tn40_phy.c`; uses `page_pool`, phylink, `u64_stats_sync`, firmware loader, and TN40 register/descriptor definitions from `tn40.h`.
- Risks: `tn40_close()` calls `netif_napi_del()` even though probe added NAPI once and reopen only calls `napi_enable()`, so repeated open/close deserves scrutiny; IRQ setup allocates PCI vectors but later requests `priv->pdev->irq` directly instead of a vector lookup helper; `tn40_set_link_speed()` is mostly magic register sequences with little abstraction.
- Study notes: compared to `tehuti.c`, the structure is cleaner and more modern, but the hardware programming model is still fundamentally the same FIFO/descriptor engine; the short-packet padding path (`b0_dma`) is a TN40-specific quirk worth tracing.

## `sources/bpf-next/drivers/net/ethernet/tehuti/tn40.h`
- Purpose: shared private header for the TN40xx driver family, defining TN40 driver state, descriptor formats, software-node scaffolding, register access helpers, and MDIO/PHY function prototypes.
- Important symbols: `tn40_priv`, `tn40_fifo`, `tn40_rxdb`, `tn40_txdb`, `tn40_rxf_desc`, `tn40_rxd_desc`, `tn40_txd_desc`, `tn40_pbl`; macro helpers `TN40_INT_REG_VAL`, `TN40_TXD_W1_VAL`, `TN40_GET_RXD_*`; software-node helpers `NODE_PROP`/`NODE_PAR_PROP`.
- Dependencies/integration: includes `tn40_regs.h`; exported declarations tie directly into `tn40_mdio.c` (`tn40_mdiobus_init`, `tn40_swnodes_cleanup`) and `tn40_phy.c` (`tn40_phy_register`, `tn40_phy_unregister`).
- Risks: like the legacy header, some macros depend on local naming/context (`TN40_MAX_TX_LEVEL` expects `priv`); RX descriptors include RSS fields but the visible RX path does not surface them to the stack; software-node arrays and embedded property tables are compact but easy to misuse if extended.
- Study notes: `tn40_priv` is the best single place to see how the new driver composes page-pool RX, phylink, MDIO, stats, and firmware-loading scratch state.

## `sources/bpf-next/drivers/net/ethernet/tehuti/tn40_mdio.c`
- Purpose: Clause 45 MDIO access layer plus synthetic software-node registration for boards that need an AQR105 PHY description.
- Important symbols: low-level accessors `tn40_mdio_read`, `tn40_mdio_write`, polling helper `tn40_mdio_wait_nobusy`, bus callbacks `tn40_mdio_read_c45`/`write_c45`, node registration `tn40_swnodes_register`, public init/cleanup `tn40_mdiobus_init`, `tn40_swnodes_cleanup`.
- Dependencies/integration: uses `mii_bus`, phylink-facing MDIO registration, `software_node`/`property_entry`, and TN40 MDIO register bits from `tn40_regs.h`; it populates `priv->mdio` for later PHY discovery in `tn40_phy.c`.
- Risks: AQR105 handling is hardcoded to PHY address 1 and a fixed compatible string plus firmware filename; cleanup paths are device-ID-specific, so partial-init failures need careful auditing.
- Study notes: this file shows how the TN40 driver bridges missing firmware/DT description by synthesizing nodes in software, which is a key integration detail for TN9510-class boards.

## `sources/bpf-next/drivers/net/ethernet/tehuti/tn40_phy.c`
- Purpose: phylink glue for TN40xx, connecting the MAC driver to the discovered PHY and translating link events into MAC speed programming and queue state changes.
- Important symbols: `tn40_link_up`, `tn40_link_down`, empty `tn40_mac_config`, `tn40_mac_ops`, `tn40_phy_register`, `tn40_phy_unregister`.
- Dependencies/integration: depends on a registered MDIO bus from `tn40_mdio.c`; creates a phylink instance with `PHY_INTERFACE_MODE_XAUI`, stores `phydev`/`phylink` in `tn40_priv`, and delegates actual speed programming to `tn40_set_link_speed()`.
- Risks: `mac_config()` is a stub, so any mode-dependent MAC setup beyond link-up/down is absent in the visible code; advertised MAC capabilities are minimal relative to the speed cases supported by `tn40_set_link_speed()`.
- Study notes: the file is intentionally small; most real behavior lives in phylink core and the speed-programming routine in `tn40.c`.

## `sources/bpf-next/drivers/net/ethernet/tehuti/tn40_regs.h`
- Purpose: TN40xx register/bitfield catalog covering FIFO windows, ISR/IMR bits, MAC filter flags, MDIO status fields, and reset/control registers.
- Important symbols: register families `TN40_REG_TX*`, `TN40_REG_RX*`, `TN40_REG_ISR*`, `TN40_REG_MDIO_*`, `TN40_REG_CTRLST`, `TN40_REG_RST_*`; masks `TN40_TXF_WPTR_WR_PTR`, `TN40_IR_*`, `TN40_GMAC_RX_FILTER_*`, `TN40_CLKPLL_*`; MDIO extractors `TN40_GET_MDIO_BUSY`, `TN40_GET_MDIO_RD_ERR`.
- Dependencies/integration: pulled in by `tn40.h`, then used across `tn40.c`, `tn40_mdio.c`, and `tn40_phy.c`.
- Risks: `TN40_REG_CTRLST_BASE` references `REG_CTRLST_PRM_ENA` instead of `TN40_REG_CTRLST_PRM_ENA`, which looks like a typo if the macro is ever used; the file is purely macro-based, so there is no type safety around address-space mixups.
- Study notes: the file is the TN40 hardware map; the split between FIFO configuration (`0x4000` range), interrupt control (`0x5100` range), and MAC/MDIO control (`0x6000`/`0x7000` ranges) mirrors the structure of `tn40.c`.

## `sources/bpf-next/drivers/net/ethernet/ti/Kconfig`
- Purpose: top-level Kconfig menu for TI Ethernet drivers and related support blocks.
- Important symbols: vendor gate `NET_VENDOR_TI`; core drivers `TI_DAVINCI_EMAC`, `TI_DAVINCI_MDIO`, `TI_CPSW`, `TI_CPSW_SWITCHDEV`, `TI_CPTS`, `TI_K3_AM65_CPSW_NUSS`, `TI_K3_AM65_CPTS`, `TI_AM65_CPSW_QOS`, plus several Keystone and PRU variants.
- Dependencies/integration: shows which subsystems are selected or implied, especially `PHYLINK`, `PAGE_POOL`, `NET_DEVLINK`, and CPTS/PTP requirements for K3 CPSW; `am65-cpsw-ethtool.c` is relevant when `TI_K3_AM65_CPSW_NUSS` is enabled, with extra behavior gated by `TI_K3_AM65_CPTS` and `TI_AM65_CPSW_QOS`.
- Risks: multiple related symbols alter runtime capability significantly; `TI_CPSW_PHY_SEL` is explicitly deprecated, so any older phy-mode expectations should be treated carefully.
- Study notes: this file is the feature matrix for TI Ethernet; it is the quickest way to understand which optional ethtool/PTP/QoS code paths can compile in.

## `sources/bpf-next/drivers/net/ethernet/ti/Makefile`
- Purpose: object composition for TI Ethernet drivers.
- Important symbols: `obj-$(CONFIG_TI_K3_AM65_CPSW_NUSS) += ti-am65-cpsw-nuss.o ...`; `ti-am65-cpsw-nuss-y := am65-cpsw-nuss.o am65-cpsw-ethtool.o`; optional additions `am65-cpsw-qos.o` and `am65-cpsw-switchdev.o`.
- Dependencies/integration: shows `am65-cpsw-ethtool.c` is always part of the AM65 NUSS build, while QoS and switchdev pieces are conditional; also shows shared support libraries (`ti-cpsw-common`, `ti-cpsw-ale`, `ti-cpsw-sl`) reused across TI drivers.
- Risks: build-time composition is nontrivial, so symbol availability in `am65-cpsw-ethtool.c` depends on both unconditional linkage and `IS_ENABLED()` guards.
- Study notes: read this file alongside Kconfig to distinguish compile-time inclusion from runtime feature gating.

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-ethtool.c`
- Purpose: ethtool implementation for AM65 CPSW slave netdevs, covering runtime PM wrapping, register dumps, queue/channel settings, stats exposure, link settings via phylink, timestamping, private flags, coalescing, and MAC Merge/IET controls.
- Important symbols: register-dump descriptors `am65_cpsw_regdump_hdr`, `am65_cpsw_regdump_item`, `am65_cpsw_regdump`; stats layout `am65_cpsw_stats_regs`, `am65_host_stats`, `am65_slave_stats`; MM helpers `am65_cpsw_get_mm`, `am65_cpsw_set_mm`, `am65_cpsw_get_mm_stats`; exported ops table `am65_cpsw_ethtool_ops_slave`.
- Dependencies/integration: depends on `am65-cpsw-nuss.h`, `am65-cpsw-qos.h`, `cpsw_ale.h`, `am65-cpts.h`, phylink, and runtime PM; it reads hardware stats from host/port stat blocks, delegates link/WOL/EEE/pause operations to phylink, and only exposes CPTS/MM features when their configs are enabled.
- Risks: the regdump comments describe `len` as “in u32”, but the formulas and `get_regs_len()` usage are byte-oriented; in `am65_cpsw_get_regs()`, the ALE-table case advances `pos` by a byte count even though `pos` indexes `u32` entries, which is worth auditing; live reconfiguration is intentionally restricted by `usage_count` and QoS conflicts.
- Study notes: this file is mostly policy glue rather than datapath logic; the most important areas are the stats/register schemas, the per-queue coalescing interface, and the MM/FPE controls that touch both ethtool and QoS state.
