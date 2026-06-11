## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-ipq806x.c`
- Purpose: Qualcomm IPQ806x platform glue for `stmmac`; `struct ipq806x_gmac` tracks NSS/QSGMII regmaps, GMAC id, core clock, and `phy_mode`. Key paths are DT parsing in `ipq806x_gmac_of_parse()`, speed/divider programming in `ipq806x_gmac_set_speed()`, and SGMII/QSGMII tuning via `ipq806x_gmac_configure_qsgmii_params()` and `..._pcs_speed()`.
- Integration/risk: depends on DT `qcom,id`, `qcom,nss-common`, `qcom,qsgmii-csr`, fixed-link speed, and `stmmaceth` clock; probe wires `set_clk_tx_rate`, FIFO sizes, and `DWMAC_CORE_GMAC` into `plat_dat`. Risks are heavy magic register programming, only RGMII/SGMII support, ignored `clk_set_rate()`/`regmap_*()` return values, and mandatory QSGMII syscon even if only some modes need it.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-loongson.c`
- Purpose: PCI glue for Loongson GMAC/GNET with custom interrupt layout and optional multi-channel DMA; `loongson_default_data()` sets queue counts/PBL/rates, `loongson_dwmac_setup()` restores a standard Synopsys ID and swaps in Loongson-specific DMA ops, and `loongson_dwmac_dma_interrupt()` decodes the custom CSR5 bit layout.
- Integration/risk: depends on PCI IDs, optional DT/ACPI IRQ and PHY-mode data, and `stmmac_libpci` helpers; probe builds `plat_stmmacenet_data`, optional per-queue MSI vectors, and platform suspend/resume hooks. Study the multi-channel branches first: checksum is disabled on nonzero TX queues for V1, MSI allocation failure silently falls back to shared IRQs, and reset may take up to 2 seconds.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-loongson1.c`
- Purpose: Loongson-1 platform glue that mainly selects MAC instance and programs SYSCON mux/shutdown bits; `ls1b_dwmac_setup()` infers GMAC0/1 from MMIO base, and `ls1b_dwmac_syscon_init()` / `ls1c_dwmac_syscon_init()` switch pinmux and PHY interface mode before core probe.
- Integration/risk: depends on `loongson,ls1-syscon` syscon and DT `phy_interface`; integration is minimal because probe just fills `plat_dat->init` and forwards to `devm_stmmac_pltfr_probe()`. Risk is brittle MAC identification by fixed base address and very narrow PHY-mode support (`RGMII_ID`/`MII` on LS1B, GMII/MII or RMII selector on LS1C).

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-lpc18xx.c`
- Purpose: very small LPC18xx/LPC43xx glue driver; only custom behavior is `lpc18xx_set_phy_intf_sel()` writing CREG6 ETHMODE bits for GMII/MII vs RMII.
- Integration/risk: depends on the `nxp,lpc1850-creg` syscon and DT-provided `phy_interface`; probe sets `core_type = DWMAC_CORE_GMAC`, stores the regmap in `bsp_priv`, and hands `set_phy_intf_sel` to the stmmac core. Risk surface is low, but unsupported interfaces fail immediately and there is no local clock/reset logic.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-mediatek.c`
- Purpose: MediaTek SoC glue with variant tables for MT2712 and MT8195; it parses per-board delay/inversion properties, converts picoseconds to hardware stages, programs interface/delay registers, and manages bulk clocks plus optional RMII internal clock.
- Integration/risk: depends on `mediatek,pericfg`, delay DT properties (`mediatek,tx-delay-ps`, `...rx-delay-ps`, inversion flags, RMII clock-source flags), and variant clock lists; probe sets resume/clks_config hooks, DMA width, WoL policy, safety features, and queue TBS defaults. Biggest study note: `mediatek_dwmac_common_data()` and `mediatek_dwmac_init()` return `int` but probe ignores both results, so allocation/interface-setup failures can be lost.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-meson.c`
- Purpose: simple Meson6/Meson8 glue that only toggles one MMIO bit in `meson6_dwmac_set_clk_tx_rate()` to distinguish 10 vs 100 Mbps.
- Integration/risk: depends on a second MMIO resource and standard DT stmmac parsing; probe stores the extra register block in `bsp_priv` and exports only `set_clk_tx_rate`. Study note: there is no explicit 1000 Mbps handling here, so this file is only meaningful for the older limited-speed Meson integration or where gigabit is handled elsewhere.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-meson8b.c`
- Purpose: richer Amlogic glue for Meson8b/Meson8m2/GXBB/AXG/G12A; it builds an internal RGMII TX clock tree from register bits, switches RMII/RGMII mode, and programs TX/RX delay paths including optional timing-adjustment clock use.
- Integration/risk: depends on DT PHY mode plus `amlogic,tx-delay-ns`, `rx-internal-delay-ps` or legacy `amlogic,rx-delay-ns`, optional `timing-adjustment` clock, and SoC-specific match data. Risks are strict delay validation, many mode-specific magic fields, and variant-dependent RX delay capabilities; if RX retiming is requested without `timing-adjustment`, probe fails.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-motorcomm.c`
- Purpose: PCI glue for Motorcomm YT6801-like GMAC4 devices; it resets the wrapper, reads MAC address patches from eFuse rows, disables OOB WoL for normal DMA interrupt delivery, and configures MSI-X/MSI.
- Integration/risk: depends on PCI BAR0 wrapper registers, eFuse patch encoding (`motorcomm_efuse_patch`), and `stmmac_libpci`; `motorcomm_default_plat_data()` sets AXI/DMA/TSO/GMII defaults while probe maps BAR0, disables ASPM L1, reads MAC from eFuse, and points `res.addr` at `GMAC_OFFSET`. Study notes: eFuse load needs a post-reset sleep, MAC fallback is random if eFuse is empty, and IRQ vector layout is hardcoded around 6 MSI-X vectors.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-nuvoton.c`
- Purpose: Nuvoton glue that programs RMII-vs-RGMII mode and per-path internal delays through a syscon-selected MISCR register; `nvt_gmac_get_delay()` maps 0..2000 ps into a 4-bit field.
- Integration/risk: depends on `nuvoton,sys` phandle args returning both regmap and MAC id, plus optional `rx-internal-delay-ps` / `tx-internal-delay-ps`; probe only installs `set_phy_intf_sel` and forwards to stmmac. Risk is narrow interface coverage (`RGMII`/`RMII` only) and coarse delay quantization/truncation.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-qcom-ethqos.c`
- Purpose: Qualcomm ETHQOS wrapper driver with per-EMAC-version power-on register tables, RGMII DLL/macro programming, optional SGMII/2500Base-X serdes coordination, dynamic link-clock rate changes, and custom DWMAC4 address maps for newer blocks.
- Integration/risk: depends on named `rgmii` resource, `rgmii`/`phyaux` link clock, optional `serdes` PHY, DT PHY mode, and version-specific match data; probe selects `fix_mac_speed` path, clock management hooks, debug dump hook, PTP ref-clock tuning, optional TSO/TBS, and serdes callbacks. Main risks are opaque magic register sequences, many poll timeouts that only log and continue, and interface toggles that reset MAC-side state.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-renesas-gbeth.c`
- Purpose: Renesas GBETH/GMAC glue driven by `renesas_gbeth_of_data`; it bulk-enables named clocks, optionally handles reset itself, optionally exposes a PCS from `pcs-handle`, and can delegate TX clock-rate changes to generic stmmac logic.
- Integration/risk: depends on matched clock lists (`tx`, `tx-180`, `rx`, `rx-180` or just `tx`), optional reset line, and optional MIIC PCS node; probe fills `init`/`exit`, `set_clk_tx_rate`, extra stmmac flags, and PCS hooks before `devm_stmmac_pltfr_probe()`. Study note: this file is mostly policy wiring; platform differences are encoded in `of_data`, not per-board conditionals.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-rk.c`
- Purpose: large Rockchip family glue layer built around `rk_gmac_ops`; it abstracts GRF/PHP-GRF register layouts, RGMII/RMII clock/divider programming, per-SoC delay writes, optional integrated PHY power sequencing, regulator control, and suspend/resume power management.
- Integration/risk: depends heavily on DT (`rockchip,grf`, optional `rockchip,php-grf`, `clock_in_out`, `tx_delay`, `rx_delay`, optional integrated PHY/reset) and on MMIO-base matching to identify MAC instances for several SoCs; probe sets `get_interfaces`, `set_clk_tx_rate`, `init/exit`, suspend/resume, and bulk clock acquisition. Risks are complexity and divergence: many SoC-specific masks, defaults are applied when DT properties are missing, some `clk_set_rate()` results are ignored, and integrated-PHY handling is easy to misread because powerup spans regulator, runtime PM, GRF writes, and reset lines.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-rzn1.c`
- Purpose: small Renesas RZN1 glue focused on PCS integration; `rzn1_dwmac_pcs_init()` looks up `pcs-handle`, creates an MIIC-backed phylink PCS, and stores it in `priv->hw->phylink_pcs`.
- Integration/risk: depends on DT `pcs-handle` and standard stmmac platform resources; probe only installs PCS init/exit/select hooks and calls `stmmac_dvr_probe()`. Risk surface is low; study this only if tracing phylink PCS attachment.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-s32.c`
- Purpose: NXP S32G/R glue that prepares dedicated TX/RX interface clocks, chooses per-queue vs shared IRQ mode, and writes a PHY-interface selection register through either syscon or MMIO.
- Integration/risk: depends on `tx`/`rx` clocks, either `nxp,phy-sel` syscon args or a second resource, and queue IRQ resources; probe sets GMAC4 mode, FIFO sizes, `init/exit`, and `set_clk_tx_rate = stmmac_set_clk_tx_rate`. Study note: `s32_gmac_write_phy_intf_select()` currently writes `S32_PHY_INTF_SEL_RGMII` unconditionally while logging the DT mode, so visible code suggests the selector path is effectively hardwired.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-socfpga.c`
- Purpose: SoCFPGA/Agilex glue with sysmgr-based PHY mode switching, optional EMAC splitter and GMII-to-SGMII adapter control, Lynx PCS/MMIO-MDIO plumbing, and Agilex5 cross-timestamp support sourced from an external SMTG block over MDIO.
- Integration/risk: depends on `altr,sysmgr-syscon` tuple, optional `altr,emac-splitter`, optional `altr,gmii-to-sgmii-converter`, reset controls, and optional `altr,f2h_ptp_ref_clk`; probe stores `fix_mac_speed`, `init`, PCS hooks, and variant-specific `setup_plat_dat()`. Risks are reset-sensitive PHY-mode writes, phymode being rewritten to GMII when splitter hardware is present, and complex timestamp logic that shares aux snapshot machinery with external snapshot support.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sophgo.c`
- Purpose: minimal Sophgo platform glue; SG2044 path only enables the TX clock and selects generic `stmmac_set_clk_tx_rate`, while SG2042 match data additionally rewrites PHY mode through `phy_fix_phy_mode_for_mac_delays()` to account for built-in RX delay.
- Integration/risk: depends on enabled `tx` clock and standard DT parsing; probe mostly adjusts flags (`SPH_DISABLE`, multicast bins) and optionally normalizes PHY mode before calling `stmmac_dvr_probe()`. Risk is that almost all behavior is delegated to core stmmac/PHY helpers, so platform quirks outside internal RX delay are not handled here.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-spacemit.c`
- Purpose: Spacemit K3 glue using an APMU syscon for interface select, wake IRQ enable, and programmable RGMII delay lines; `spacemit_dwmac_detected_delay_value()` converts ps delays into hardware codes with a fixed step/factor.
- Integration/risk: depends on `spacemit,apmu` phandle args carrying control and delay-register offsets, optional `tx-internal-delay-ps` / `rx-internal-delay-ps`, and standard stmmac resources; probe exports `get_interfaces` plus `set_phy_intf_sel`, preprograms delays, and updates wake-IRQ enable based on `wol_irq`. Risks are tight delay-range validation, only wake IRQ bit being managed despite other control bits existing, and no stored/useful TX clock hookup beyond enabling it.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-starfive.c`
- Purpose: StarFive glue that writes PHY-interface selection into a syscon-selected field and, for JH7100, programs a fixed GTX clock delay-chain register; it also enables TX/GTX clocks and optionally exposes generic TX-rate switching.
- Integration/risk: depends on `starfive,syscon` phandle args `[offset, shift]`, `tx` and `gtx` clocks, and optional `starfive,tx-use-rgmii-clk`; probe sets `dma_cfg->dche`, `EN_TX_LPI_CLK_PHY_CAP`, and `bsp_priv`. Risk is sparse local validation: only RMII/RGMII are accepted, and the delay-chain programming is a hardcoded SoC constant.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sti.c`
- Purpose: STMicroelectronics STiH4xx glue that selects PHY interface and TX retime source in syscon, with runtime retime adjustments in `stih4xx_fix_retime_src()` based on interface, speed, external PHY clock presence, and optional `st,tx-retime-src`.
- Integration/risk: depends on `st,syscon`, optional `st,ext-phyclk`, optional `st,gmac_en`, optional `st,tx-retime-src`, and `sti-ethclk`; probe installs `set_phy_intf_sel`, `fix_mac_speed`, and simple clock init/exit hooks. Study note: retime-source policy is the core of this file; most risk comes from undocumented board clock topology mismatches rather than algorithmic complexity.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-stm32.c`
- Purpose: STM32 MCU/MP1/MP13/MP25 glue with variant ops for syscfg mode programming, ETH_CK source selection/validation, suspend-time clock handling, and optional wake IRQ setup when low-power wake relies on PWR.
- Integration/risk: depends on multiple clocks (`mac-clk-tx`, `mac-clk-rx`, optional `eth-ck`, `ethstp`, `syscfg-clk`), `st,syscon` args, and several DT booleans (`st,ext-phyclk`, `st,eth-clk-sel`, `st,eth-ref-clk-sel`); probe parses variant data, runs init before driver probe, and wires suspend/resume callbacks. Risks are configuration sensitivity and mode/clock coupling: invalid ETH_CK rates are rejected per PHY mode, and MP1/MP13/MP25 differ in register layout and clear/set semantics.

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sun55i.c`
- Purpose: Allwinner sun55i GMAC200 glue that writes a single syscon register to select MII/RGMII/RMII and encode internal TX/RX delays in 100 ps units, then enables MBUS and optional PHY regulator.
- Integration/risk: depends on a `syscon` phandle, optional `tx-internal-delay-ps` / `rx-internal-delay-ps`, `mbus` clock, and optional `phy` regulator; probe also sets `SPH_DISABLE` and `host_dma_width = 32` before `devm_stmmac_pltfr_probe()`. Study note: this is a compact board-configuration driver; the main pitfalls are strict delay formatting and limited interface support.
