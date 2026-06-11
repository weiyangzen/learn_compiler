## `sources/bpf-next/drivers/phy/marvell/phy-berlin-sata.c`
- Purpose: Marvell Berlin SATA PHY provider; exposes one generic PHY per DT child and programs SATA-specific vendor registers on power-on.
- Important symbols: `phy_berlin_priv` holds shared MMIO/clock/lock state; `phy_berlin_desc` maps each child `reg` to a power bit and lane index; `phy_berlin_sata_reg_setbits()` is the indirect register writer; `BG2_PHY_BASE` vs `BG2Q_PHY_BASE` comes from compatible.
- Dependencies/integration: Linux generic PHY, DT child nodes, one clock, memory resource, `devm_of_phy_provider_register()` with custom `phy_berlin_sata_phy_xlate()`.
- Risks: `of_get_child_count()` counts disabled children but probe populates only available ones, so `priv->phys[i]` can remain `NULL` and later be dereferenced in `phy_berlin_sata_phy_xlate()`; clock enable return values are ignored; no `args_count` validation before reading `args->args[0]`.
- Study notes: power-on sequence explicitly configures MBUS sizes, 25 MHz refclk, 6 Gbps max generation, 40-bit width, and Gen3 controller speed via `PORT_SCR_CTL`.

## `sources/bpf-next/drivers/phy/marvell/phy-berlin-usb.c`
- Purpose: single-port Berlin USB PHY driver that resets the block and writes a fixed PLL/TX/RX/analog tuning sequence on `power_on`.
- Important symbols: `phy_berlin_pll_dividers[]` selects SoC-specific divider words from match data; `phy_berlin_usb_priv` stores base/reset/divider; only `power_on` is implemented.
- Dependencies/integration: generic PHY core, reset framework, MMIO resource, OF match data via `device_get_match_data()`, simple provider translation.
- Risks: no power-off or lock/calibration polling, so success only means registers were written; repeated writes to `USB_PHY_TX_CTRL0` are opaque magic sequencing; reset return value is ignored.
- Study notes: `"marvell,berlin2-usb-phy"` and `"marvell,berlin2cd-usb-phy"` differ only in PLL divider programming.

## `sources/bpf-next/drivers/phy/marvell/phy-mmp3-hsic.c`
- Purpose: minimal MMP3 HSIC PHY driver that enables HSIC mode and PLL bypass during PHY init.
- Important symbols: `HSIC_CTRL`, `HSIC_ENABLE`, `PLL_BYPASS`; `mmp3_hsic_phy_init()` is the only functional operation.
- Dependencies/integration: generic PHY framework, one MMIO resource, OF compatible `"marvell,mmp3-hsic-phy"`.
- Risks: no deinit/power-off/calibration flow, so lifecycle is intentionally shallow; `linux/delay.h` is included but unused, suggesting stripped-down vendor logic.
- Study notes: this file is a good example of a PHY driver that exists mainly to set a small boot-time policy bitfield.

## `sources/bpf-next/drivers/phy/marvell/phy-mmp3-usb.c`
- Purpose: MMP3 USB2 PHY init/calibration driver with different register programming for A0 vs B0 silicon.
- Important symbols: `u2o_get/set/clear()` wrap read-modify-write with posted-read flushes; `mmp3_usb_phy_init()` programs PLL/TX/RX/ANA/OTG; `mmp3_usb_phy_calibrate()` performs timed VCO/TX RCAL sequencing and polls `USB2_PLL_READY_MASK_MMP3`.
- Dependencies/integration: generic PHY with `.init` and `.calibrate`, MMP CPU revision helpers from `linux/soc/mmp/cputype.h`, MMIO resource, OF provider.
- Risks: unsupported revisions return `-ENODEV`; no explicit power-off path; timing is hardcoded from vendor diagrams and would be fragile to IP revisions.
- Study notes: the comments document the calibration waveform timing, which is the main non-obvious behavior in the file.

## `sources/bpf-next/drivers/phy/marvell/phy-mvebu-a3700-comphy.c`
- Purpose: multi-protocol COMPHY mux/PHY driver for Armada 3700, covering SATA, USB3, PCIe, and Ethernet/SGMII/1000Base-X/2500Base-X across three lanes.
- Important symbols: `mvebu_a3700_comphy_modes[]` is the legal mode matrix; `mvebu_a3700_comphy_lane` stores lane mode/submode/inversion; `comphy_lane_reg_set()` abstracts direct vs indirect lane register access; large `gbe_phy_init[]`/`gbe_phy_init_fix[]` tables encode 40 MHz Ethernet tuning.
- Dependencies/integration: generic PHY `.set_mode/.power_on/.power_off`, DT child `reg` per lane, optional `"xtal"` clock to distinguish 25 vs 40 MHz, several MMIO regions named by resource.
- Risks: heavy dependence on magic register sequences copied from firmware/U-Boot; `mvebu_a3700_comphy_xlate()` assumes two phandle args and uses `args->args[1]` without local count checks; selector state is shared and protected only around the selector register, not around all lane programming.
- Study notes: probe powers every lane off to avoid bootloader dependence; actual hardware setup is deferred until `set_mode()` plus `power_on()`.

## `sources/bpf-next/drivers/phy/marvell/phy-mvebu-a3700-utmi.c`
- Purpose: Armada 3700 UTMI PHY driver for the USB2 side of host-only and OTG-capable ports.
- Important symbols: `mvebu_a3700_utmi_caps` selects `usb32` register layout differences; `mvebu_a3700_utmi_phy_power_on()` sets PLL divisors, enables misc USB2 power bits, optionally powers OTG and disables charger detection, then polls three calibration-done bits plus PLL lock.
- Dependencies/integration: MMIO UTMI block plus syscon regmap `"marvell,usb-misc-reg"`, OF match data for host vs OTG compatibles, generic PHY provider.
- Risks: `power_off()` accesses `USB2_PHY_CTRL()` through `utmi->regs` with raw `readl/writel`, while `power_on()` correctly updates that register through `utmi->usb_misc`; that mismatch is a likely bug because those control bits are documented as “USB miscellaneous registers,” not PHY-local registers.
- Study notes: probe explicitly powers the PHY off after creation, so later consumers start from a known state.

## `sources/bpf-next/drivers/phy/marvell/phy-mvebu-cp110-comphy.c`
- Purpose: CP110 COMPHY driver that prefers firmware-assisted configuration through ARM SMC and falls back to an in-kernel “legacy” path for some Ethernet modes.
- Important symbols: `mvebu_comphy_cp110_modes[]` maps lane/port/mode/submode to both firmware mode IDs and legacy mux values; `COMPHY_FW_PARAM_*` macros encode the SMC ABI; `mvebu_comphy_smc()` issues `COMPHY_SIP_POWER_ON/OFF`; legacy helpers implement SGMII/RXAUI/10GBASE-R programming.
- Dependencies/integration: generic PHY `.set_mode/.power_on/.power_off`, system-controller regmap, several clocks (`mg_clk`, `mg_core_clk`, `axi_clk`), firmware that understands the COMPHY SMC IDs, DT child lanes plus phandle arg 0 as port.
- Risks: firmware fallback is incomplete: `mvebu_comphy_power_on_legacy()` only supports Ethernet submodes, so SATA/USB3/PCIe still fail if SMC is unsupported; probe intentionally does not power anything off for compatibility, leaving initial state firmware-dependent.
- Study notes: `PHY_INTERFACE_MODE_1000BASEX` is normalized to `SGMII`; PCIe submode is repurposed as lane width.

## `sources/bpf-next/drivers/phy/marvell/phy-mvebu-cp110-utmi.c`
- Purpose: CP110 UTMI PHY driver for up to two USB2 ports with shared PLL and optional device-mode muxing.
- Important symbols: `mvebu_cp110_utmi_port` stores port ID, `dr_mode`, and `swap_dx`; `mvebu_cp110_utmi_port_setup()` programs PLL, impedance, squelch, charger thresholds, and optional D+/D- swap; `SYSCON_USB_CFG_REG` controls the single device controller mux and global PLL bit.
- Dependencies/integration: syscon `"marvell,system-controller"`, MMIO UTMI resource, child nodes with `reg`, `of_usb_get_dr_mode_by_phy()`, optional `swap-dx-lanes` property, generic PHY provider.
- Risks: only one child may be peripheral; extra peripheral-mode children are silently downgraded to host with an error log; power-off walks both ports to decide whether the shared PLL can be disabled, so syscon state is a cross-port dependency.
- Study notes: power-on deliberately power-cycles the port before reconfiguration, which matters for reproducibility after bootloader setup.

## `sources/bpf-next/drivers/phy/marvell/phy-mvebu-sata.c`
- Purpose: simple mvebu SATA PHY on/off driver with no mode switching or calibration.
- Important symbols: `SATA_PHY_MODE_2` power bits force TX/RX/PLL/IVREF up; `SATA_IF_CTRL` `CTRL_PHY_SHUTDOWN` gates the block; `priv` carries one clock and one base.
- Dependencies/integration: generic PHY provider, named `"sata"` clock, one MMIO resource, built in via `builtin_platform_driver`.
- Risks: ignores `clk_prepare_enable()` return values and does no readiness polling; functionality assumes fixed hardware defaults beyond the two touched registers.
- Study notes: probe powers the PHY off immediately because boot firmware may have left it enabled.

## `sources/bpf-next/drivers/phy/marvell/phy-pxa-28nm-hsic.c`
- Purpose: PXA1928 28 nm HSIC PHY with explicit init/power/exit sequencing.
- Important symbols: `wait_for_reg()` centralizes `readl_poll_timeout`; `mv_hsic_phy_init()` sets PLL dividers and powers the PLL; `mv_hsic_phy_power_on()` enables HSIC, waits for impedance calibration, then optionally waits for connect interrupt.
- Dependencies/integration: generic PHY `.init/.power_on/.power_off/.exit`, one clock, MMIO resource, OF compatible `"marvell,pxa1928-hsic-phy"`.
- Risks: connect interrupt wait can timeout even if the PHY is otherwise usable; power-off only clears HSIC enable and leaves PLL/clock shutdown to `.exit`; clock-enable return is ignored.
- Study notes: the driver distinguishes init-time PLL bring-up from power-on-time link readiness.

## `sources/bpf-next/drivers/phy/marvell/phy-pxa-28nm-usb2.c`
- Purpose: PXA1928 28 nm USB2 PHY driver with init-time PLL/TX/RX/OTG programming and power state control via VBUS-valid override bits.
- Important symbols: `mv_usb2_phy_28nm_init()` performs the whole analog setup and waits for PLL/impedance/SQ calibration; `mv_usb2_phy_28nm_power_on()` sets `PHY_28NM_CTRL3_*VALID`; `.exit` powers down PLL/analog/OTG and disables the clock.
- Dependencies/integration: generic PHY lifecycle, one clock, MMIO resource, OF compatible `"marvell,pxa1928-usb-phy"`.
- Risks: `mv_usb2_phy_28nm_power_off()` appears wrong: it writes `readl(...) | ~(flags)`, which sets unrelated bits instead of clearing the intended validity flags; mixed `readl/writel` vs `readw/writew` access widths in `.exit` deserve hardware-spec confirmation.
- Study notes: calibration waits are centralized and all failures drop the clock before returning.

## `sources/bpf-next/drivers/phy/marvell/phy-pxa-usb.c`
- Purpose: older Marvell PXA/MMP UTMI PHY driver with version-specific initialization for MMP2, PXA910, and PXA168.
- Important symbols: `pxa_usb_phy_version` selects special cases; `u2o_*` helpers do posted writes with readback; `pxa_usb_phy_init()` performs UTMI power-up, PLL/TX/RX tuning, VCO/RCAL pulses, optional PXA168 IVREF/OTG tweaks.
- Dependencies/integration: generic PHY `.init/.exit`, DT match data or non-DT lookup fallback (`phy_create_lookup()` for legacy UDC/EHCI/OTG drivers), one MMIO resource.
- Risks: PLL-ready timeout only emits a warning and still returns success; no clock resource is used despite `clk.h` include; lots of magic values are version-gated but otherwise undocumented.
- Study notes: PXA168 has the largest divergence, including a board-specific IVREF override and OTG add-on enable.

## `sources/bpf-next/drivers/phy/mediatek/Kconfig`
- Purpose: Kconfig menu for MediaTek PHY drivers.
- Important symbols/configuration: `PHY_MTK_PCIE`, `PHY_MTK_XFI_TPHY`, `PHY_MTK_TPHY`, `PHY_MTK_UFS`, `PHY_MTK_XSPHY`, `PHY_MTK_HDMI`, `PHY_MTK_MIPI_CSI_0_5`, `PHY_MTK_MIPI_DSI`, `PHY_MTK_DP`; all `select GENERIC_PHY`.
- Dependencies/integration: each symbol encodes build-time dependencies like `COMMON_CLK`, `REGULATOR`, `OF_ADDRESS`, `HAS_IOMEM`, or `ARCH_MEDIATEK || COMPILE_TEST`.
- Risks: this file only controls build visibility; if new source files are added without new symbols or Makefile entries, they will be unreachable.
- Study notes: HDMI and MIPI DSI are split into common driver plus SoC-specific backends in later files.

## `sources/bpf-next/drivers/phy/mediatek/Makefile`
- Purpose: build wiring for MediaTek PHY objects.
- Important symbols/configuration: single-object drivers are direct `obj-$(CONFIG_...) += ...`; HDMI and MIPI DSI use composite objects (`phy-mtk-hdmi-drv.o`, `phy-mtk-mipi-dsi-drv.o`) assembled from common and SoC files.
- Dependencies/integration: determines final link units and therefore which helpers can be shared as normal C symbols instead of headers.
- Risks: every new SoC backend must be added here or it will never build.
- Study notes: DP, PCIe, TPHY, UFS, XSPHY, XFI are each standalone translation units in this subset.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-dp.c`
- Purpose: MediaTek DisplayPort PHY wrapper that initializes default lane drive parameters, exposes DP link-rate/SSC configuration, and supports software reset.
- Important symbols: `mtk_dp_phy_init()` bulk-writes six driving parameter words to all four lanes; `mtk_dp_phy_configure()` interprets `phy_configure_opts_dp` link rates 1620/2700/5400/8100; `mtk_dp_phy_reset()` toggles `DP_GLB_SW_RST_PHYD`.
- Dependencies/integration: relies on a `struct regmap *` passed via `dev->platform_data`, not on DT resources; creates a generic PHY but only registers a lookup when there is no OF node.
- Risks: probe fails if platform data is absent; link-rate handling hard-fails unknown values and assumes caller set `opts->dp.set_rate`; no MMIO mapping or provider registration occurs here, so some external parent driver must instantiate it correctly.
- Study notes: this is effectively a PHY personality layer over someone else’s register map ownership.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt2701.c`
- Purpose: MT2701-specific HDMI PHY PLL/TMDS implementation used by the common HDMI framework.
- Important symbols: `mtk_hdmi_phy_pll_ops` implements prepare/unprepare/set_rate/recalc; `mtk_hdmi_phy_2701_conf` plugs those ops plus TMDS enable/disable callbacks into the shared driver.
- Dependencies/integration: depends on common `struct mtk_hdmi_phy` and register helpers from `phy-mtk-io.h`; linked into `phy-mtk-hdmi-drv.o`.
- Risks: PLL prepare/unprepare and TMDS enable/disable duplicate almost identical sequences, which can drift; `determine_rate()` is a stub that does not constrain or refine the request.
- Study notes: rate programming is mostly fixed-formula with coarse `pos_div` thresholds and fixed feedback/impedance constants.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt8173.c`
- Purpose: MT8173-specific HDMI PHY backend with its own PLL math and bias/impedance tuning rules.
- Important symbols: `mtk_hdmi_pll_set_rate()` chooses pre-dividers and TX settings from pixel clock, using common `hdmi_phy->ibias` and `ibias_up`; `mtk_hdmi_phy_8173_conf` advertises `CLK_SET_RATE_PARENT | CLK_SET_RATE_GATE`.
- Dependencies/integration: common HDMI framework supplies device fields and generic PHY plumbing; this file only implements SoC-specific clock/TMDS callbacks.
- Risks: `recalc_rate()` returns cached `pll_rate` instead of reconstructing hardware state; no explicit PLL lock/status polling; rate thresholds embed policy such as the 165 MHz impedance switch.
- Study notes: `determine_rate()` changes the requested parent clock depending on whether the pixel clock is above 74.25 MHz.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt8195.c`
- Purpose: MT8195 HDMI PHY backend with more complex PLL math, TMDS ratio switching for high rates, and a registered 5 V regulator control.
- Important symbols: `mtk_hdmi_pll_calc()` derives `txprediv/txposdiv/pcw/digital_div`; `mtk_hdmi_pll_drv_setting()` tunes bias and impedance by TMDS rate; `mtk_hdmi_phy_configure()` sets PLL rate from `opts->dp.link_rate`; `mtk_hdmi_pwr5v_regulator_ops` exposes `hdmi-pwr5v`.
- Dependencies/integration: uses common HDMI framework, `phy-mtk-hdmi-mt8195.h` register definitions, regulator core, and DP-style configure opts.
- Risks: configure path uses `opts->dp` for an HDMI PHY, so caller/callee contract is non-obvious; PLL math rejects rates outside 25–594 MHz; many reserved-bit writes and magic constants make hardware-porting risk high; no visible lock polling.
- Study notes: `tmds_over_340M` is latched during PLL calculation and later used to switch the HDMI 2.0 clock/data ratio.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt8195.h`
- Purpose: MT8195 HDMI PHY register and field definitions plus PLL math constants shared by the C backend.
- Important symbols/configuration: `PCW_DECIMAL_WIDTH`, `PLL_PREDIV`, `PLL_FBKDIV_HS3`, register blocks `HDMI_1_CFG_*`, `HDMI_1_PLL_CFG_*`, `HDMI_CTL_*`.
- Dependencies/integration: included only by `phy-mtk-hdmi-mt8195.c`; acts as the hardware contract for that implementation.
- Risks: several macros name reserved bits, which signals tight coupling to a specific hardware spec revision.
- Study notes: the fields are organized by analog lane config, PLL config, and top-level clock/control areas.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi.c`
- Purpose: common MediaTek HDMI PHY framework that instantiates the PHY, registers a PLL clock output, and delegates SoC-specific behavior through `mtk_hdmi_phy_conf`.
- Important symbols: `mtk_hdmi_phy_power_on/off()` wrap `clk_prepare_enable()` around per-SoC TMDS callbacks; `mtk_hdmi_phy_probe()` maps registers, gets `pll_ref`, registers the PLL clock, reads DT tuning values (`clock-output-names`, `mediatek,ibias`, `mediatek,ibias_up`), creates the PHY, optionally registers a regulator, and publishes an OF clock provider.
- Dependencies/integration: all SoC backends in this directory, common clock framework, generic PHY, optional regulator framework.
- Risks: `mediatek,ibias` and `mediatek,ibias_up` are read unconditionally for all compatibles in this subset; `conf` is treated as mutable though sourced from match data; failure checking only ensures TMDS callbacks exist, not every optional callback.
- Study notes: `pll_default_off` is used to clear any bootloader-enabled output stage before consumers start using the PHY.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi.h`
- Purpose: shared interface definitions for the MediaTek HDMI PHY family.
- Important symbols: `struct mtk_hdmi_phy_conf` callback table; `struct mtk_hdmi_phy` runtime state including PLL clock, optional regulator, drive impedance, ibias values, and `tmds_over_340M`.
- Dependencies/integration: consumed by common driver and all SoC-specific HDMI files.
- Risks: shared mutable state is spread across callbacks, so backend implementations depend on consistent initialization order from the common driver.
- Study notes: this header is the best map of what SoC backends are allowed to customize.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-io.h`
- Purpose: tiny register helper header used across MediaTek PHY drivers.
- Important symbols: `mtk_phy_clear_bits()`, `mtk_phy_set_bits()`, `mtk_phy_update_bits()`, and `mtk_phy_update_field()` with compile-time mask validation via `BUILD_BUG_ON_MSG`.
- Dependencies/integration: imported by HDMI, MIPI CSI, MIPI DSI, PCIe, and likely other MediaTek PHY drivers.
- Risks: assumes 32-bit MMIO accesses and contiguous constant field masks; no explicit barrier semantics beyond normal `readl/writel`.
- Study notes: `mtk_phy_update_field()` is the idiomatic field setter throughout the MediaTek code.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-csi-0-5-rx-reg.h`
- Purpose: register map header for MediaTek MIPI CSI/CD-PHY RX v0.5.
- Important symbols/configuration: `MIPI_RX_ANA*`, `MIPI_RX_WRAPPER80_CSIXA`, and field macros for clock-mode selection, EQ tuning, reserve bits, reset mode, and byte-clock inversion.
- Dependencies/integration: used by `phy-mtk-mipi-csi-0-5.c`.
- Risks: header exposes raw hardware fields with limited semantic grouping; CSI0 vs CSI1/2 differences are encoded only by naming conventions in comments.
- Study notes: the opening comment is important because CSIXA/CSI0A vs CSI1A field names are easy to misuse.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-csi-0-5.c`
- Purpose: MediaTek CSI RX PHY driver for MT8365, supporting D-PHY and CD-PHY-capable hardware but only D-PHY operating mode in this implementation.
- Important symbols: `mtk_mipi_cdphy_port` stores PHY type/mode/num_lanes; `mtk_mipi_phy_power_on()` hardcodes a 4-data-plus-1-clock mapping across CSIXA/CSIXB, sets byte-clock inversion, runs type-specific analog EQ tuning, and powers bandgap; `mtk_mipi_cdphy_xlate()` enforces phandle args for CDPHY blocks.
- Dependencies/integration: generic PHY provider, `num-lanes` DT property, optional `phy-type` property, helper macros from `phy-mtk-io.h` and RX register header.
- Risks: only 4D1C D-PHY mode is truly implemented, even for CDPHY-capable instances; non-4-lane DPHY configurations are not explicitly rejected but the power-on mapping remains fixed; `mode` is stored but not used after translation.
- Study notes: EQ tuning is duplicated for both A and B halves because the IP is split into two mirrored register windows.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi-mt8173.c`
- Purpose: MT2701/MT8173-specific MIPI DSI TX PLL and signal-control backend.
- Important symbols: `mtk_mipi_tx_pll_prepare()` calculates `txdiv/txdiv0/txdiv1`, powers bandgap/LDOs, writes PCW into `MIPITX_DSI_PLL_CON2`, and enables fractional mode; `mtk_mipi_tx_power_on_signal()` and `_off_signal()` toggle lane LDO outputs and pad tie-low.
- Dependencies/integration: exported `mt2701_mipitx_data` and `mt8173_mipitx_data` are consumed by the common MIPI TX driver.
- Risks: hardcoded 26 MHz reference clock and strict data-rate bins; no PLL-ready polling; prepare path contains most hardware sequencing, so failures after partial programming may leave state behind.
- Study notes: `mppll_preserve` differs between MT2701 and MT8173 and is surfaced through the shared data struct.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi-mt8183.c`
- Purpose: MT8183-specific MIPI DSI TX backend with a different PLL register layout and optional calibration data application.
- Important symbols: `mtk_mipi_tx_pll_enable()/disable()` use `RG_DSI_PLL_POSDIV` bins and PCW in `MIPITX_PLL_CON0`; `mtk_mipi_tx_config_calibration_data()` fans `rt_code[5]` into per-lane registers; power-on/off callbacks manage bandgap, pad tie-low, switch controls, voltage reference, and clock-mode enable.
- Dependencies/integration: consumed via `mt8183_mipitx_data` by the common MIPI TX framework; optional `rt_code[]` comes from common nvmem parsing.
- Risks: rate bins top out at `>= 2 GHz` in code even though common determine-rate clamps to 1.6 GHz; calibration data programming is bit-serial and opaque without the hardware spec; comments around “Switch ON/OFF each Lane” reflect hardware switch semantics, not literal power.
- Study notes: unlike the mt8173 backend, this file does not use `prepare/unprepare` clock ops but plain `enable/disable`.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi.c`
- Purpose: common MediaTek MIPI TX framework that registers the PLL clock, generic PHY, and optional calibration-data consumption.
- Important symbols: `mtk_mipi_tx_pll_set_rate()/recalc_rate()` just cache the requested `data_rate`; `mtk_mipi_tx_power_on/off()` delegate signal staging to SoC callbacks around PLL clock enable; `mtk_mipi_tx_get_calibration_datal()` parses three `u32` words from nvmem into five `rt_code` entries.
- Dependencies/integration: SoC data from match table, generic PHY, clock framework, optional nvmem cell `"calibration-data"`, OF clock provider.
- Risks: calibration parser silently ignores absent data and only validates `len >= 3 * sizeof(u32)`; helper name typo suggests low churn; runtime correctness depends on backend PLL ops interpreting cached `data_rate`.
- Study notes: the common layer is intentionally thin; almost all electrical behavior lives in the per-SoC backend files.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi.h`
- Purpose: shared declarations for the MediaTek MIPI TX family.
- Important symbols: `struct mtk_mipitx_data` carries backend PLL ops and signal callbacks; `struct mtk_mipi_tx` stores register base, requested rate, drive strength, calibration codes, backend data, and `clk_hw`.
- Dependencies/integration: included by common and per-SoC MIPI TX files; exports backend data objects and common PLL helpers.
- Risks: no locking/state machine fields, so the code assumes PHY operations are serialized by consumers/framework.
- Study notes: `mipitx_drive` and `rt_code[]` are the DT/nvmem-derived tuning knobs that feed into SoC backends.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-pcie.c`
- Purpose: MediaTek PCIe PHY driver that mainly restores software-loaded eFuse impedance values into PHY SIF registers during `phy_init()`.
- Important symbols: `mtk_pcie_phy_data` describes SoC lane count and whether software eFuse loading is supported; `mtk_pcie_lane_efuse` holds per-lane TX PMOS/TX NMOS/RX selections; `mtk_pcie_read_efuse()` reads `glb_intr` and per-lane `nvmem-cells`; `mtk_pcie_phy_init()` writes them back.
- Dependencies/integration: generic PHY `.init`, SIF MMIO resource named `"sif"`, optional nvmem provider, OF match currently only for `"mediatek,mt8195-pcie-phy"`.
- Risks: probe intentionally tolerates most eFuse-read failures except `-EPROBE_DEFER`/`-ENOMEM`, so systems may silently run without tuning; driver creates one PHY object even though register programming is per-lane.
- Study notes: this is less of a full PHY bring-up driver and more of a persistence/retuning layer that must be rerun after hardware reset or resume.
