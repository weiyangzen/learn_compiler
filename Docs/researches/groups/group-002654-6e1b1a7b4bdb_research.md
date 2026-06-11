## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sun8i.c`
- Allwinner sun8i/sun50i glue for `stmmac`: defines SoC variants (`emac_variant_*`), Sunxi-private state (`sunxi_priv_data`), full custom `stmmac_dma_ops`/`stmmac_ops`, syscon/regmap programming for PHY mode and RX/TX delay, optional internal PHY power/reset, and MDIO mux switching between internal/external PHY.
- Integration is probe-time heavy: `sun8i_dwmac_probe()` builds `plat_stmmacenet_data`, sets `STMMAC_FLAG_HAS_SUN8I`, then relies on runtime PM and `stmmac_pltfr_probe()`. Risks/study notes: `sun8i_dwmac_dma_interrupt()` reports RX timeout/overflow via `tx_hard_error`; `dump_regs()` skips `0x32` even though the loop is 4-byte aligned; many `regmap_field_write()` calls ignore return codes; MDIO mux changes require MAC reset to latch syscon state.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sunxi.c`
- Older sun7i/A20 glue: `sunxi_priv_data` only tracks PHY interface, TX clock, and optional PHY regulator; `sun7i_gmac_init()/exit()` switch TX clocking between `125MHz` GMII/RGMII and `25MHz` MII, and `sun7i_set_clk_tx_rate()` updates the clock on speed changes.
- Integration surface is minimal: probe fills `plat_dat->core_type = DWMAC_CORE_GMAC`, installs init/exit and `set_clk_tx_rate`, then hands off to `devm_stmmac_pltfr_probe()`. Risks/study notes: `clk_set_rate()` and `clk_prepare_enable()` return values are mostly unchecked in the RGMII path, so clock-programming failures can be silent.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-tegra.c`
- NVIDIA Tegra234 MGBE glue for an XGMAC-based design: owns bulk clocks, MAC/PCS resets, IOMMU stream ID programming, wrapper/XPCS register windows, suspend/resume hooks, and explicit SERDES bring-up/tear-down (`mgbe_uphy_lane_bringup_serdes_*`) using polling over wrapper bits.
- Integration is with `stmmac_dvr_probe()` rather than the simple platform wrapper: probe prepares clocks/resets/XPCS state, sets `DWMAC_CORE_XGMAC`, TSO, PMT, custom MDIO reset needs, large FIFOs, and `STMMAC_FLAG_SERDES_UP_AFTER_PHY_LINKUP`. Risks/study notes: resume has partial cleanup on error paths; clock name fallback for legacy `ptp-ref` is device-tree compatibility logic worth remembering.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-thead.c`
- T-HEAD TH1520 glue that drives a separate APB register block for interface mode, TX-clock direction, clock divider, and RX/TX delay controls; key helpers are `thead_dwmac_set_phy_if()`, `thead_dwmac_set_txclk_dir()`, `thead_set_clk_tx_rate()`, and `thead_dwmac_enable_clk()`.
- Integration is straightforward: probe maps the second resource as APB glue space, stores it in `plat->bsp_priv`, and installs `init` plus `set_clk_tx_rate`. Risks/study notes: init hardcodes RX/TX delay fields to zero instead of reading DT tuning; APB clock is treated as optional for old DTs, so speed-change failures can become board-specific.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-visconti.c`
- Toshiba Visconti glue controlling a SoC-specific Ethernet clock/reset mux block through `REG_ETHER_CONTROL` and `REG_ETHER_CLOCK_SEL`; `visconti_eth_set_clk_tx_rate()` reprograms internal clock routing differently for RGMII, RMII, and MII/GMII.
- Probe wires `set_clk_tx_rate`, enables a `phy_ref_clk`, initializes hardware interface selection via `stmmac_get_phy_intf_sel()`, sets `plat_dat->dma_cfg->aal = 1`, then calls `stmmac_dvr_probe()`. Risks/study notes: `visconti_eth_init_hw()` return value is ignored; `visconti_eth_clock_remove()` disables `priv->plat->stmmac_clk` even though this file did not acquire it, so clock ownership is tightly coupled to generic stmmac behavior.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac100.h`
- Header for the 10/100 DWMAC generation: defines legacy MAC CSR offsets (`MAC_CONTROL`, `MAC_MII_ADDR`, hash/VLAN/flow-control regs), DMA bus/threshold constants, and missed-frame counter bitfields used by the old MAC/DMA implementations.
- Integration role is ABI-like: `dwmac100_core.c` and `dwmac100_dma.c` consume these offsets/masks, and the exported `dwmac100_dma_ops` symbol binds the DMA backend. Study note: this generation exposes much smaller feature surface than GMAC/GMAC4 and lacks newer per-channel abstractions.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac1000.h`
- Header for the GMAC 10/100/1000 generation: declares MAC register layout, interrupt masks, PMT/EEE/PTP offsets, address register formulas, frame-filter and debug bits, plus DMA bus/operation-mode masks and flow-control thresholds.
- It is the contract for `dwmac1000_core.c` and `dwmac1000_dma.c`; notable symbols are `GMAC_INT_DEFAULT_MASK`, `GMAC_PCS_BASE`, `GMAC_RGSMIIIS`, and the extensive FIFO/threshold encodings. Study note: many later core behaviors still mirror patterns first defined here.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac1000_core.c`
- Implements the GMAC core callback table `dwmac1000_ops`: core init, interrupt masking, RX checksum enable, MAC address programming, multicast/unicast filtering, flow control, PMT, EEE/LPI, PCS handling, debug counter extraction, loopback, setup, and 1588 auxiliary snapshot/PTP enable flow.
- Integration is dense with generic helpers like `stmmac_integrated_pcs_init()`, `stmmac_set_mac_addr()`, `stmmac_get_ptptime()`, and `ptp_clock_event()`. Risks/study notes: `set_filter()` depends on `dev->base_addr` rather than `hw->pcsr`; extended hash support only covers `mcbitslog2` 6/7/8; PTP AUX snapshot enable waits for `GMAC_PTP_TCR_ATSFC` to clear and returns `-EOPNOTSUPP` for unsupported request types.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac1000_dma.c`
- GMAC DMA backend `dwmac1000_dma_ops`: AXI tuning, per-channel init, RX/TX descriptor base programming, flow-control-aware RX/TX operating modes, register dump, hardware feature decode from `DMA_HW_FEATURE`, and RX watchdog programming.
- Integration role is to supply the generic driver with a feature-rich but pre-DWMAC4 DMA model using `DMA_CHAN_*` macros from `dwmac_dma.h`. Risks/study notes: RX flow control is only enabled for FIFO sizes `>= 4096`; capability extraction assumes nonzero `DMA_HW_FEATURE`; logging in `dwmac1000_dma_axi()` is unconditional `pr_info()`.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac100_core.c`
- Minimal 10/100 MAC core backend `dwmac100_ops`: init, register dump, MAC address read/write, multicast hash filtering, simple flow control, loopback, and `dwmac100_setup()` link/MII description.
- Integration with generic stmmac is intentionally sparse: no RX IPC, no PMT, no IRQ-status decoding, and `set_umac_addr()` ignores `reg_n` because this generation only exposes the base address slot. Study note: this is the simplest reference point for legacy STMMAC behavior.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac100_dma.c`
- Legacy DMA backend for the 10/100 core: programs bus mode/PBL, descriptor base addresses, TX threshold mode, register dumping, and missed-frame diagnostics via `DMA_MISSED_FRAME_CTR`.
- Integration uses the common helpers from `dwmac_lib.c` for start/stop/IRQ handling and exports `dwmac100_dma_ops`. Risks/study notes: there is no RX cut-through/store-and-forward tuning callback here, and TX threshold logic only handles coarse `32/64/128` cases.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4.h`
- Main register/mask header for DWMAC4/5 EQoS-class cores: MAC config/filter/queue routing, MTL queue control, interrupt bits, HW feature registers, L3/L4 filters, timestamp status, and address helper functions parameterized by optional `dwmac4_addrs`.
- Integration role is foundational for `dwmac4_core.c`, `dwmac4_dma.c`, `dwmac4_lib.c`, and `dwmac5.c`. Study note: the address helper indirection is important because some platforms relocate MAC/MTL/DMA sub-blocks without changing higher-level logic.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_core.c`
- Implements DWMAC4/4.10/5.10 MAC-side callbacks: PCS init, core init, queue enable/prio/routing, MTL scheduler programming, CBS shaping, filter programming, flow control, PMT, EEE/LPI, IRQ handling, debug extraction, ARP offload, source-address insertion, and L3/L4 filter programming.
- Integration is the central modern MAC backend: `dwmac4_ops`, `dwmac410_ops`, and `dwmac510_ops` differ mainly by helper choice and 5.x extras (`dwmac5_*`). Risks/study notes: unicast slot clearing writes all the way to `GMAC_MAX_PERFECT_ADDRESSES` rather than `hw->unicast_filter_entries`; promiscuous mode interacts specially with VLAN-fail queueing through `GMAC_RXQ_CTRL4`.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_descs.c`
- Descriptor-ops implementation for databook 4.xx: decodes TX/RX writeback status, VLAN/tag/timestamp fields, prepares normal and TSO TX descriptors, initializes RX/TX descriptors, sets owners and interrupt bits, programs context descriptors (MSS, VLAN, TBS), and exposes ring display helpers.
- Integration is through `dwmac4_desc_ops` and `dwmac4_ring_mode_ops`; this file is the concrete ABI between software and DMA descriptor format. Risks/study notes: correctness depends on endianness-safe bit handling and the `dma_wmb()` before setting OWN on first TX descriptors; RX timestamp extraction polls up to 10 times before returning busy.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_descs.h`
- Bitfield header for DWMAC4 descriptor layouts: normal/context TX fields (`TDES2/3/4/5`), normal RX writeback/read fields (`RDES0..3`), ownership bits, checksum/timestamp flags, buffer-valid bits, and exported ops declarations.
- Integration role is purely structural but critical: all descriptor encode/decode in `dwmac4_descs.c` relies on these masks matching hardware exactly. Study note: several masks reuse the same word for read vs writeback formats, so caller context matters.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_dma.c`
- Modern DMA backend for DWMAC4/4.10: AXI/system-bus tuning, per-channel RX/TX/base/ring init, dumps, RX watchdog, MTL RX/TX operation-mode programming, hardware feature discovery, TSO/SPH/TBS enablement, queue mode selection, and buffer-size programming.
- Integration combines DMA register programming with MTL queue state, using optional `dwmac4_addrs` indirection everywhere and exporting both `dwmac4_dma_ops` and `dwmac410_dma_ops`. Risks/study notes: `DMA_CHANNEL_NB_MAX` in the companion header limits dumps to one channel despite comments describing up to eight; `enable_tbs()` writes global `DMA_TBS_CTRL` as a side effect of per-channel enable.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_dma.h`
- Header for DWMAC4 DMA/channel register layout: system-bus and bus-mode offsets, per-channel register address helpers, interrupt mask bits for 4.00 and 4.10, ring/tail/watchdog/status registers, and prototypes for library routines implemented in `dwmac4_lib.c`.
- Integration role is the DMA-side ABI for all DWMAC4+ queue/channel operations. Study note: the comment says hardware supports up to 8 RX/TX channels, but `DMA_CHANNEL_NB_MAX` is set to `1`, which matters for helpers that iterate channels.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_lib.c`
- Shared DWMAC4 DMA/MAC helper library: reset via `DMA_BUS_MODE_SFT_RESET`, tail-pointer/ring-length programming, DMA start/stop, IRQ enable/disable, channel interrupt decoding, and DWMAC4-specific MAC-address programming and MAC RX/TX enable control.
- Integration is low-level plumbing used by `dwmac4_dma_ops` and modern MAC ops (`stmmac_dwmac4_set_mac_addr()`, `stmmac_dwmac4_set_mac()`). Risks/study notes: DMA start helpers also force `GMAC_CONFIG_TE/RE`; stop helpers only stop DMA, so full MAC disable is left to higher layers.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac5.c`
- Adds 5.xx-only features on top of DWMAC4: automotive safety/ECC/parity/timeout configuration and reporting, RX parser table programming (`dwmac5_rxp_config()`), and flexible PPS output scheduling (`dwmac5_flex_pps_config()`).
- Integration points are consumed from `dwmac410_ops`/`dwmac510_ops`; safety code maps hardware bits to `stmmac_safety_stats`, and RX parser programming temporarily disables RX and the parser while writing table entries through indirect access registers. Risks/study notes: safety-stat dumping depends on struct field layout via `offsetof`; RX parser ordering logic is priority-based and fragment-aware, so malformed entry graphs would be hard to debug.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac5.h`
- Header for DWMAC5 extras: safety/ECC/parity/FSM/PPS/RX-parser register offsets and masks, VLAN-fail queue routing bits, and function prototypes for `dwmac5.c`.
- Integration role is additive rather than standalone: these definitions extend `dwmac4.h` semantics for 5.x-capable ops tables. Study note: `GMAC_RXQ_CTRL4` and `GMAC_INT_FPE_EN` are the visible signs that some queue/filter behaviors differ materially from pure DWMAC4.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac_dma.h`
- Common pre-DWMAC4 DMA register header: legacy CSR offsets, interrupt/status masks, single-base plus channelized address macros, AXI bus-mode fields, hardware-feature register offset, register-count constants, and prototypes for generic DMA helpers in `dwmac_lib.c`.
- Integration role is shared by `dwmac100_dma.c`, `dwmac1000_dma.c`, and `dwmac_lib.c`. Study note: this header mixes true legacy single-engine registers with channelized aliases, which is why both older and GMAC-era DMA backends can share the same helper layer.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac_lib.c`
- Generic helper library for legacy/GMAC DMA and common MAC operations: DMA reset, poll-demand kick, IRQ mask toggling, DMA start/stop, IRQ decoding, TX FIFO flush, generic MAC address read/write, and generic MAC RX/TX enable.
- Integration is broad: old DMA backends delegate most mechanics here, and MAC helpers are reused across multiple cores. Risks/study notes: `dwmac_dma_flush_tx_fifo()` busy-waits with no timeout; interrupt clearing writes only low status bits; the normal RX path checks `DMA_INTR_ENA` at the global offset, matching the legacy register model rather than per-channel DWMAC4 behavior.
