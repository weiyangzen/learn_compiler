## `sources/bpf-next/drivers/phy/samsung/phy-samsung-usb2.c`
- Purpose: generic Samsung USB1.1/2.0 PHY provider that binds a SoC-specific config table from DT and exposes one or more `struct phy` instances.
- Important symbols: `samsung_usb2_phy_power_on/off()` sequence regulator -> controller clock -> ref clock -> SoC callback; `samsung_usb2_phy_xlate()` indexes `args->args[0]`; `samsung_usb2_phy_probe()` allocates a flex-array `instances[]`, maps PHY/PMU/sysreg resources, gets `"phy"`/`"ref"` clocks, optional `"vbus"` regulator, and creates all PHYs.
- Dependencies/config: relies on `of_device_get_match_data()`, `syscon_regmap_lookup_by_phandle()` for `"samsung,pmureg-phandle"` and optional `"samsung,sysreg-phandle"`, plus config objects gated by `CONFIG_PHY_EXYNOS*`/`CONFIG_PHY_S5PV210_USB2`.
- Integration role: thin framework layer; SoC behavior lives in per-SoC config callbacks and tables declared in the header.
- Risks/study notes: shared clocks/regulator are enabled per-instance with no explicit refcounting here, so correctness depends on PHY consumer lifecycle and SoC callbacks. Locking only wraps SoC power callbacks, implying register programming races were expected there, not around clock/regulator operations.

## `sources/bpf-next/drivers/phy/samsung/phy-samsung-usb2.h`
- Purpose: shared ABI between Samsung USB2 PHY core and SoC-specific implementation files.
- Important symbols: `samsung_usb2_phy_instance`, `samsung_usb2_phy_driver`, `samsung_usb2_common_phy`, `samsung_usb2_phy_config`; config supports per-PHY `power_on/off`, `rate_to_clk`, `has_mode_switch`, `has_refclk_sel`.
- Dependencies/config: pulls in clk, regmap, regulator, spinlock, and generic PHY headers; exports config objects for six SoC families.
- Integration role: defines the contract used by `phy-samsung-usb2.c` and by unseen SoC config sources.
- Risks/study notes: `label` is mutable `char *`, not `const char *`; `int_cnt/ext_cnt` exist in instances but are unused in the visible core, so their meaning is elsewhere.

## `sources/bpf-next/drivers/phy/socionext/Kconfig`
- Purpose: Kconfig surface for UniPhier PHY drivers: USB2, USB3, PCIe, AHCI.
- Important symbols/config: `PHY_UNIPHIER_USB2`, `PHY_UNIPHIER_USB3`, `PHY_UNIPHIER_PCIE`, `PHY_UNIPHIER_AHCI`; each selects `GENERIC_PHY`, USB2 also selects `MFD_SYSCON`.
- Dependencies: mostly `ARCH_UNIPHIER || COMPILE_TEST`, `OF`, `HAS_IOMEM`; PCIe and AHCI default to their controller configs.
- Integration role: controls which driver objects in the local Makefile are built.
- Risks/study notes: USB3 support is split across HS and SS PHY object files in Makefile, but Kconfig presents them as one option.

## `sources/bpf-next/drivers/phy/socionext/Makefile`
- Purpose: object wiring for UniPhier PHY drivers.
- Important symbols: `phy-uniphier-usb2.o`, `phy-uniphier-usb3hs.o`, `phy-uniphier-usb3ss.o`, `phy-uniphier-pcie.o`, `phy-uniphier-ahci.o`.
- Integration role: `CONFIG_PHY_UNIPHIER_USB3` builds both HS and SS halves, matching the split driver design.
- Risks/study notes: no composite object; each source is a standalone platform driver.

## `sources/bpf-next/drivers/phy/socionext/phy-uniphier-ahci.c`
- Purpose: AHCI/SATA PHY driver for multiple UniPhier SoCs with legacy Pro4 and newer PXs2/PXs3 flows.
- Important symbols: SoC hooks in `uniphier_ahciphy_soc_data`; per-SoC init/power routines program low-level PLL/TX/RX registers and poll readiness with `readl_poll_timeout()`. Generic PHY ops use `.init/.exit/.power_on/.power_off`.
- Dependencies/config: requires multiple clocks/resets named `"link"`, optional `"phy"`, and for legacy `"gio"`, `"pm"`, `"tx"`, `"rx"`; match table selects `uniphier_pro4_data`, `uniphier_pxs2_data`, or `uniphier_pxs3_data`.
- Integration role: provides the SATA PHY to AHCI controller consumers through `of_phy_simple_xlate`.
- Risks/study notes: `uniphier_ahciphy_pxs3_init()` appears to compute `TXCTRL1`/`RXCTRL` values but never writes them back, unlike nearby code paths; if intentional, hardware may depend only on side effects from reads/dummy delay, otherwise this is a likely bug. Clock/reset unwind paths are carefully staged.

## `sources/bpf-next/drivers/phy/socionext/phy-uniphier-pcie.c`
- Purpose: PCIe PHY driver for UniPhier legacy and newer SoCs, including dual-PHY handling and syscon-based mode selection.
- Important symbols: TESTIO helpers (`uniphier_pciephy_testio_*`) read/write internal PHY parameter space; `uniphier_pciephy_set_param()` updates EQ/VCO/PLL fields; `uniphier_pciephy_init()` enables clocks/resets, forces single-port selection, optionally tunes one or two PHYs, then deasserts PHY reset.
- Dependencies/config: legacy path uses `"gio"` and `"link"` clocks/resets; non-legacy uses unnamed clock/reset; optional `"socionext,syscon"` regmap is used by `set_phymode` callbacks for LD20/NX1.
- Integration role: exposes one PHY provider for PCIe consumers and handles board/SoC muxing into PCIe mode.
- Risks/study notes: syscon mode change is best-effort and silently skipped if phandle lookup fails. Parameter tuning is entirely table-free and hard-coded in source, making silicon revisions sensitive to this file.

## `sources/bpf-next/drivers/phy/socionext/phy-uniphier-usb2.c`
- Purpose: simple UniPhier USB2 PHY driver that configures per-port syscon registers and optional VBUS.
- Important symbols: `uniphier_u2phy_soc_data` holds two register writes per port; `uniphier_u2phy_init()` writes them; `uniphier_u2phy_xlate()` walks a linked list of child PHY nodes to match `args->np`.
- Dependencies/config: parent node must resolve to a syscon regmap; child nodes need `reg` indexes selecting entries in the SoC data table; optional `"vbus"` regulator.
- Integration role: one provider node can expose multiple child PHYs with per-port settings.
- Risks/study notes: `dev_set_drvdata(dev, priv)` stores only the last allocated node, but the `next` chain links back through all earlier nodes, so translation works by reverse traversal. Optional regulator is fetched from the parent device for each child, not child-specific.

## `sources/bpf-next/drivers/phy/socionext/phy-uniphier-usb3hs.c`
- Purpose: HS-PHY half of UniPhier USB3, handling parent/controller clocks, PHY clocks/resets, register tuning, and optional NVMEM trimming.
- Important symbols: trim path via `uniphier_u3hsphy_get_nvparams()` and `trim_func`; `uniphier_u3hsphy_update_config()` either applies trim values or falls back to default HSDISC settings; `uniphier_u3hsphy_set_param()` writes micro-register fields through CFG1 address/data strobes.
- Dependencies/config: named clocks `"link"`, optional `"gio"` for legacy, `"phy"`, optional `"phy-ext"`; resets mirror those names; optional `"vbus"` regulator; NVMEM cells named `"rterm"`, `"sel_t"`, `"hs_i"`.
- Integration role: consumed by USB3 controller/device-tree nodes as the HS portion of the PHY stack.
- Risks/study notes: trim parameters of all-zero are treated as “unprogrammed”, which is explicit behavior. Legacy probe path never initializes `clk_parent_gio`/`rst_parent_gio` for non-legacy devices, yet `init/exit` unconditionally operate on them; unless `clk_prepare_enable(NULL)`/reset helpers tolerate NULL in this kernel branch, this is a notable correctness concern.

## `sources/bpf-next/drivers/phy/socionext/phy-uniphier-usb3ss.c`
- Purpose: SS-PHY half of UniPhier USB3, programming vendor test interface parameters for various SoCs.
- Important symbols: `uniphier_u3ssphy_testio_write()` and `uniphier_u3ssphy_set_param()` manage indirect register access; generic ops mirror HS driver with `.init/.exit/.power_on/.power_off`.
- Dependencies/config: same broad clock/reset model as HS driver: `"link"`, optional `"gio"` for legacy, `"phy"`, optional `"phy-ext"`, optional `"vbus"`.
- Integration role: paired with the HS PHY driver under the same `CONFIG_PHY_UNIPHIER_USB3`.
- Risks/study notes: same structural concern as HS driver: non-legacy devices do not fetch `clk_parent_gio`/`rst_parent_gio`, but init/exit still use them unconditionally. Parameter tables are fixed in source and differ by SoC compatibility.

## `sources/bpf-next/drivers/phy/sophgo/Kconfig`
- Purpose: enable Sophgo CV18XX/SG200X USB2 PHY support.
- Important symbols/config: `PHY_SOPHGO_CV1800_USB2`.
- Dependencies: `ARCH_SOPHGO || COMPILE_TEST`, `MFD_SYSCON`, `USB_SUPPORT`; selects `GENERIC_PHY`.
- Integration role: build gate for the single Sophgo PHY source.
- Risks/study notes: constrained to USB2/DWC2-style use per help text; no separate OTG feature gate.

## `sources/bpf-next/drivers/phy/sophgo/Makefile`
- Purpose: build rule for Sophgo USB2 PHY.
- Important symbols: `phy-cv1800-usb2.o`.
- Integration role: straightforward one-config to one-object mapping.
- Risks/study notes: none beyond module split simplicity.

## `sources/bpf-next/drivers/phy/sophgo/phy-cv1800-usb2.c`
- Purpose: Sophgo CV1800/SG2000 USB2 PHY that mainly manages syscon mode bits and three clocks.
- Important symbols: `cv1800_usb_phy_set_mode()` toggles ID override and VBUS power bits for host/device/OTG; `cv1800_usb_phy_set_clock()` forces app/lpm/stb rates to fixed constants.
- Dependencies/config: regmap is taken from the parent device’s OF node via syscon; required clocks `"app"`, `"lpm"`, `"stb"` are acquired already enabled.
- Integration role: exposes one PHY to the USB controller and centralizes clock programming plus host/device mux state.
- Risks/study notes: `support_otg` is hard-coded false, so `PHY_MODE_USB_OTG` becomes a no-op rather than an error. A spinlock exists in the private struct but is unused. `dev_info()` logs every mode change, which may be noisy.

## `sources/bpf-next/drivers/phy/spacemit/Kconfig`
- Purpose: Kconfig for SpacemiT K1 PCIe/combo PHY and USB2 PHY drivers.
- Important symbols/config: `PHY_SPACEMIT_K1_PCIE`, `PHY_SPACEMIT_K1_USB2`.
- Dependencies: PCIe depends on `COMMON_CLK`, `HAS_IOMEM`, `OF`; USB2 depends on `COMMON_CLK`, `USB_COMMON`, `(ARCH_SPACEMIT || COMPILE_TEST) && OF`.
- Integration role: enables the two SpacemiT driver objects in the Makefile.
- Risks/study notes: PCIe defaults on for `ARCH_SPACEMIT`, USB2 does not.

## `sources/bpf-next/drivers/phy/spacemit/Makefile`
- Purpose: build rules for SpacemiT K1 PHY drivers.
- Important symbols: `phy-k1-pcie.o`, `phy-k1-usb2.o`.
- Integration role: simple config/object mapping.
- Risks/study notes: none.

## `sources/bpf-next/drivers/phy/spacemit/phy-k1-pcie.c`
- Purpose: complex K1 PHY provider covering one combo PCIe/USB3 PHY and two PCIe-only PHYs, with shared TX/RX termination calibration.
- Important symbols: private PLL clock implemented with `clk_hw`; combo-PHY mode selection via `k1_combo_phy_sel()` and PMU regmap; calibration path `k1_pcie_combo_phy_calibrate()` populates static global `k1_phy_rterm`; `k1_pcie_combo_phy_xlate()` uses a phandle argument to lock the combo PHY into `PHY_TYPE_PCIE` or `PHY_TYPE_USB3`.
- Dependencies/config: combo PHY needs `"spacemit,apmu"` syscon and extra PCIe app clocks/resets (`dbi`, `mstr`, `slv`) for probe-time calibration; all PHYs need a `"phy"` reset deasserted at probe; DT `num-lanes` can reduce lanes.
- Integration role: central PHY block for K1 PCIe and USB3 controllers; also exports a per-PHY PLL clock internally for enable sequencing.
- Risks/study notes: calibration state is a static global, so behavior is cross-instance/global rather than per-device. Probe ordering is enforced with `-EPROBE_DEFER` for non-combo PHYs until calibration exists. `k1_combo_phy_sel()` uses `!regmap_test_bits(...) == usb`, which is compact but easy to misread during review.

## `sources/bpf-next/drivers/phy/spacemit/phy-k1-usb2.c`
- Purpose: SpacemiT K1 USB2 PHY init/teardown and host-disconnect handling over an MMIO regmap.
- Important symbols: `spacemit_usb2phy_init()` enables the clock, programs 24 MHz divider settings, polls `PHY_PLL_RDY`, then enables clocks/resets and HSTXP logic; `.disconnect` writes `PHY_K1_HS_HOST_DISC_CLR`.
- Dependencies/config: one prepared clock, one MMIO resource converted to regmap; generic PHY ops use `.init/.exit/.disconnect`.
- Integration role: low-level bring-up helper for K1 UDC/EHCI/OTG/XHCI according to Kconfig help.
- Risks/study notes: uses `clk_enable/clk_disable` instead of prepare/unprepare in init/exit because the clock was obtained pre-prepared. Failure path after `clk_enable()` oddly calls `clk_disable()` immediately inside the error branch before returning, which is harmless but unusual. No explicit reset controller use is visible.

## `sources/bpf-next/drivers/phy/st/Kconfig`
- Purpose: STMicro PHY driver menu for MiPHY, picoPHY, ComboPHY, and STM32 USBPHYC blocks.
- Important symbols/config: `PHY_MIPHY28LP`, `PHY_ST_SPEAR1310_MIPHY`, `PHY_ST_SPEAR1340_MIPHY`, `PHY_STIH407_USB`, `PHY_STM32_COMBOPHY`, `PHY_STM32_USBPHYC`.
- Dependencies: architecture-specific gates, `GENERIC_PHY` selected by all; STM32 USBPHYC also depends on `COMMON_CLK`.
- Integration role: exposes multiple generations of ST PHY IP families.
- Risks/study notes: only the USB picoPHY option explicitly depends on `RESET_CONTROLLER`, though several drivers visibly use reset APIs.

## `sources/bpf-next/drivers/phy/st/Makefile`
- Purpose: object wiring for ST PHY drivers.
- Important symbols: one source per config option.
- Integration role: straightforward build mapping across six driver families.
- Risks/study notes: none.

## `sources/bpf-next/drivers/phy/st/phy-miphy28lp.c`
- Purpose: large multi-protocol MiPHY28lp driver for STiH407 supporting SATA, PCIe, and USB3 child PHYs behind one provider.
- Important symbols: extensive register tables for PLL ratios and per-generation tuning; `miphy28lp_xlate()` selects protocol from phandle args and resolves per-child address regions; `miphy28lp_init_*()` programs glue syscfg and protocol-specific PHY/PIPE settings; shared `miphy_mutex` serializes init.
- Dependencies/config: requires a `st,syscfg` regmap, child resets `"miphy-sw-rst"`, child `reg-names` resources for protocol-specific MMIO regions (`"sata-up"`, `"pcie-up"`, `"usb3-up"`, `"pipew"`), plus DT booleans and values like `st,ssc-on`, `st,sata-gen`.
- Integration role: provider for multiple child PHY nodes and multiple protocols, translating DT phandle args directly into PHY type.
- Risks/study notes: heavy use of magic register values and banked writes means behavior is silicon-specific and hard to validate without docs. `PHY_TYPE_name[]` indexing assumes enum values from `<dt-bindings/phy/phy.h>` line up with `PHY_TYPE_SATA/PCIE/USB3`. Initialization paths mix setup and bring-up, so repeated `.init` calls deserve scrutiny.

## `sources/bpf-next/drivers/phy/st/phy-spear1310-miphy.c`
- Purpose: SPEAr1310 SATA/PCIe MiPHY switch/configuration driver.
- Important symbols: `spear1310_miphy_xlate()` captures the requested mode from phandle args; only PCIe mode has visible init/exit handlers (`spear1310_miphy_pcie_init/exit()`), which program misc syscon bits based on `phy-id`.
- Dependencies/config: DT must provide `misc` syscon phandle and `phy-id`; mode is passed by consumer via phandle args.
- Integration role: exposes one PHY that can be consumed either as SATA or PCIe, but visible programming support is PCIe-only.
- Risks/study notes: SATA enum value exists but has no init/exit implementation in this file, so SATA mode likely relies on defaults or is incomplete here. `priv->mode` is global per provider, so multiple distinct consumers requesting different modes would conflict.

## `sources/bpf-next/drivers/phy/st/phy-spear1340-miphy.c`
- Purpose: SPEAr1340 SATA/PCIe MiPHY switch driver with explicit SATA power-domain handling.
- Important symbols: `spear1340_miphy_sata_init/exit()` program misc regs, power SATA domain, and deassert/assert SATA reset with fixed sleeps; PCIe path only updates config regs. PM sleep hooks re-run SATA exit/init.
- Dependencies/config: requires `misc` syscon phandle; phandle args select SATA vs PCIe mode.
- Integration role: protocol mux/config block between consumers and shared MiPHY hardware.
- Risks/study notes: same shared-mode caveat as SPEAr1310: `priv->mode` is a single mutable field. Sleep management only special-cases SATA. Delays are fixed `msleep(20)` windows rather than status polling.

## `sources/bpf-next/drivers/phy/st/phy-stih407-usb.c`
- Purpose: STiH407 USB2 picoPHY port driver using syscfg regmap and resets.
- Important symbols: `stih407_usb2_pico_ctrl()` deasserts global reset and sets default port config; `.init` writes default PHY parameters then deasserts per-port reset; `.exit` reasserts only port reset.
- Dependencies/config: DT `st,syscfg` phandle args must supply two register offsets; reset controls named `"global"` and `"port"`.
- Integration role: one PHY instance per port, with shared global reset kept active across ports.
- Risks/study notes: global reset is never reasserted on exit by design; correctness depends on system power management cutting power when all ports are reset. Error handling ignores return from `reset_control_deassert(phy_dev->rstc)` in the helper.

## `sources/bpf-next/drivers/phy/st/phy-stm32-combophy.c`
- Purpose: STM32MP25 ComboPHY driver that can be claimed as PCIe or USB3 and programs syscfg/PLL behavior accordingly.
- Important symbols: `stm32_combophy_xlate()` enforces one phandle arg (`PHY_TYPE_PCIE`/`PHY_TYPE_USB3`) and forbids pad clock use with USB3; `stm32_combophy_pll_init()` derives refclk/PLL settings from actual clock rate, optional SSC, optional impedance/vswing/rx-equalizer DT properties; suspend/resume `NOIRQ` hooks disable/restore clocks for wakeup.
- Dependencies/config: clocks `"apb"`, `"ker"`, optional `"pad"`; exclusive `"phy"` reset; syscfg regmap found by compatible `"st,stm32mp25-syscfg"`; optional IRQ for wakeup if `wakeup-source` is set.
- Integration role: central mux/config and PLL bring-up layer for STM32MP25 PCIe or USB3 consumers.
- Risks/study notes: `combophy->type` is mutable global state set by xlate, so one provider supports one selected role at a time. Property validation is strict and returns `-EINVAL` for out-of-range impedance/vswing/equalizer values. Runtime PM bookkeeping is manual and intertwined with init/exit.

## `sources/bpf-next/drivers/phy/st/phy-stm32-usbphyc.c`
- Purpose: STM32 USB PHY controller driver exposing multiple UTMI PHY ports plus a derived 48 MHz clock output.
- Important symbols: PLL bring-up is reference-counted with `atomic_t n_pll_cons`; `stm32_usbphyc_phy_tuning()` maps many DT tuning properties into `TUNE` bits; `stm32_usbphyc_of_xlate()` also configures the UTMI switch for port 1 consumers; `stm32_usbphyc_clk48_register()` exports `ck_usbo_48m`.
- Dependencies/config: one parent clock, optional reset, two regulators `vdda1v1`/`vdda1v8`, optional per-port `vbus` regulators, child nodes with `reg` index; switch selection is encoded in phandle args for port 1.
- Integration role: both a PHY provider and clock provider for STM32MP1 USB subsystems.
- Risks/study notes: PLL consumer refcount spans PHY ports and exported clock users, which is subtle but deliberate. Child PHYs are stored by probe order while `index` comes from DT `reg`, so readers need to distinguish array position from hardware index. Resume reapplies tune registers and switch state but not full PHY init.

## `sources/bpf-next/drivers/phy/starfive/Kconfig`
- Purpose: Kconfig entries for StarFive JH7110 D-PHY RX/TX, PCIe/USB3 PHY, and USB2 PHY.
- Important symbols/config: `PHY_STARFIVE_JH7110_DPHY_RX`, `..._DPHY_TX`, `..._PCIE`, `..._USB`.
- Dependencies: mostly `HAS_IOMEM`; D-PHY options also select `GENERIC_PHY_MIPI_DPHY`; USB depends on `USB_SUPPORT`.
- Integration role: build gating for four StarFive sources.
- Risks/study notes: PCIe help explicitly mentions USB3 reuse, matching the driver’s mode-switch logic.

## `sources/bpf-next/drivers/phy/starfive/Makefile`
- Purpose: build rules for StarFive PHY drivers.
- Important symbols: `phy-jh7110-dphy-rx.o`, `phy-jh7110-dphy-tx.o`, `phy-jh7110-pcie.o`, `phy-jh7110-usb.o`.
- Integration role: one object per Kconfig symbol.
- Risks/study notes: none.

## `sources/bpf-next/drivers/phy/starfive/phy-jh7110-dphy-rx.c`
- Purpose: JH7110 MIPI D-PHY RX driver configuring lane maps, precounters, clocks, reset, and regulator.
- Important symbols: `stf_dphy_configure()` writes fixed lane enable/swap and counter values using `info->maps`; `.power_on` enables runtime PM, regulator, sets fixed clock rates, deasserts reset.
- Dependencies/config: clocks `"cfg"`, `"ref"`, `"tx"`, reset array, regulator `"mipi_0p9"`, runtime PM.
- Integration role: generic PHY provider for a D-PHY RX consumer.
- Risks/study notes: configure path ignores `opts` contents entirely and always programs hard-coded values plus mapping data. Clock-rate changes are unchecked in power-on; failures from `clk_set_rate()` are ignored.

## `sources/bpf-next/drivers/phy/starfive/phy-jh7110-dphy-tx.c`
- Purpose: JH7110 MIPI D-PHY TX driver with a large bitrate-to-register lookup table.
- Important symbols: `reg_configs[]` maps aligned HS bitrates to PLL/timing values; `stf_dphy_configure()` rounds bitrate up to 10 MHz and programs lane swap, HS resistors, PLL, and timing registers; `stf_dphy_validate()` only accepts `PHY_MODE_MIPI_DPHY`.
- Dependencies/config: `txesc` clock, `"sys"` reset, runtime PM, match-data lane map.
- Integration role: provider for MIPI DSI/CSI TX-style users needing MIPI D-PHY configuration.
- Risks/study notes: unknown bitrates fall back to table index 0 because `stf_dphy_get_config_index()` returns 0 on miss, so unsupported rates silently use 160 MHz settings. `opts` validation is minimal beyond mode checking.

## `sources/bpf-next/drivers/phy/starfive/phy-jh7110-pcie.c`
- Purpose: JH7110 PCIe 2.0 PHY driver that can switch into USB3 mode when syscon resources are present.
- Important symbols: `jh7110_pcie_phy_set_mode()` switches between PCIe and USB host/device/OTG modes; `phy_usb3_mode_set()` and `phy_pcie_mode_set()` update STG/SYS syscon mux bits and PLL control; `phy_kvco_gain_set()` writes fixed KVCO tuning registers at probe.
- Dependencies/config: optional `starfive,sys-syscon` and `starfive,stg-syscon` phandle-args provide the control register offsets; one MMIO region.
- Integration role: shared PCIe/USB3 PHY abstraction for JH7110 systems where the same block is muxed.
- Risks/study notes: if syscon resources are absent, driver still probes but USB3 mode requests fail. `mode` is cached locally and defaults to zero-initialized enum value, so first explicit switch matters.

## `sources/bpf-next/drivers/phy/starfive/phy-jh7110-usb.c`
- Purpose: JH7110 USB2 PHY driver handling clocking, low-speed keepalive, and syscon split-connect control.
- Important symbols: `usb2_phy_set_mode()` accepts host/device/OTG, toggles LS keepalive except in device mode, and sets `USB_PDRSTN_SPLIT` in sys syscon; `.init` sets the 125 MHz clock rate, enables `app_125m`, and forces RX normal power.
- Dependencies/config: clocks `"125m"` and `"app_125m"`, MMIO base, syscon by compatible `"starfive,jh7110-sys-syscon"`.
- Integration role: USB2 PHY provider for Cadence USB on JH7110.
- Risks/study notes: no explicit power-off/reset logic beyond disabling `app_125m`. Syscon is looked up after provider registration object creation but before probe returns, so failure aborts the whole driver.

## `sources/bpf-next/drivers/phy/sunplus/Kconfig`
- Purpose: enable Sunplus SP7021 USB2 PHY.
- Important symbols/config: `PHY_SUNPLUS_USB`.
- Dependencies: `OF`, `SOC_SP7021 || COMPILE_TEST`, selects `GENERIC_PHY`.
- Integration role: build gate for the Sunplus USB2 source.
- Risks/study notes: help text mentions charger and multiple power-down modes, matching some visible register programming.

## `sources/bpf-next/drivers/phy/sunplus/Makefile`
- Purpose: build rule for Sunplus USB2 PHY.
- Important symbols: `phy-sunplus-usb2.o`.
- Integration role: simple one-driver mapping.
- Risks/study notes: none.

## `sources/bpf-next/drivers/phy/sunplus/phy-sunplus-usb2.c`
- Purpose: SP7021 USB2 PHY driver that performs clock/reset bring-up, OTP-based disconnect-voltage tuning, charger config, and PLL toggling.
- Important symbols: `update_disc_vol()` reads NVMEM cell `"disc_vol"` and writes `CONFIG7`; `sp_uphy_init()` programs many magic values across PHY and “moon4” register blocks; `sp_uphy_power_on/off()` toggle PLL power-off selector bits with delays.
- Dependencies/config: named MMIO resources `"phy"` and `"moon4"`, one clock, one exclusive reset, optional DT property `sunplus,disc-vol-addr-off`, optional NVMEM cell.
- Integration role: low-level USB2 PHY provider for SP7021 controllers.
- Risks/study notes: `update_disc_vol()` does not clearly initialize `set` if cell lookup fails without `-EPROBE_DEFER`; it later falls back when `IS_ERR(otp_v) || set == 0`, but the `set` read path deserves careful review. Many writes are full-register magic constants, so ABI is tightly coupled to this hardware generation.

## `sources/bpf-next/drivers/phy/tegra/Kconfig`
- Purpose: Tegra PHY configuration menu for XUSB pad controller and Tegra194/234 P2U.
- Important symbols/config: `PHY_TEGRA_XUSB`, `PHY_TEGRA194_P2U`.
- Dependencies: XUSB requires `ARCH_TEGRA && USB_SUPPORT`; P2U allows `ARCH_TEGRA || COMPILE_TEST`; both select appropriate PHY frameworks.
- Integration role: gates the Tegra Makefile object composition.
- Risks/study notes: XUSB is a multi-object composite, P2U is standalone.

## `sources/bpf-next/drivers/phy/tegra/Makefile`
- Purpose: build logic for Tegra PHY drivers.
- Important symbols: `phy-tegra-xusb.o` composite from `xusb.o` plus SoC-specific `xusb-tegra*.o`; standalone `phy-tegra194-p2u.o`.
- Integration role: maps architecture configs into the XUSB composite and P2U standalone module.
- Risks/study notes: XUSB source set changes with SoC arch config; P2U is simpler and SoC-selected at runtime by OF match.

## `sources/bpf-next/drivers/phy/tegra/phy-tegra194-p2u.c`
- Purpose: Tegra194/234 PIPE-to-UPHY helper PHY used by PCIe/UPHY subsystems.
- Important symbols: `tegra_p2u_power_on()` enables skip-size protection optionally, configures Gen3/Gen4 EQ training bits, RX debounce timer, and optional one-direction search behavior; `tegra_p2u_calibrate()` enables L2 exit rate change.
- Dependencies/config: one named MMIO resource `"ctl"`; DT boolean `nvidia,skip-sz-protect-en`; OF match data distinguishes Tegra194 vs Tegra234 with `one_dir_search`.
- Integration role: generic PHY provider consumed by higher-level PCIe blocks, mostly as a small register-programming shim.
- Risks/study notes: no explicit power-off/exit path; state is programmed once on power-on/calibrate. Behavior is purely register writes with no status polling, so any sequencing requirements must be satisfied by consumers.
