## `sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8mq-usb.c`
- Purpose: Generic PHY provider for NXP i.MX8MQ/i.MX8MP/i.MX95 USB PHYs. It handles register bring-up, VBUS/clock sequencing, optional PHY tuning from firmware properties, and i.MX95 Type-C analog crossbar (TCA) orientation switching.
- Important symbols/configuration: `struct imx8mq_usb_phy`, `struct tca_blk`, `imx8mq_usb_phy_init()`, `imx8mp_usb_phy_init()`, `imx8mq_phy_power_on/off()`, `imx8m_get_phy_tuning_data()`, `imx8m_phy_tune()`. DT matches select different `phy_ops`; tuning comes from `fsl,phy-*` properties with i.MX95-specific conversion helpers.
- Dependencies/integration: Uses generic PHY, clocks (`phy`, optional `alt`), `vbus` regulator, OF match data, optional second MMIO resource for TCA, and Type-C switch registration via `typec_switch_register()`. Registers as an OF PHY provider with `of_phy_simple_xlate`.
- Risks/study notes: Error paths around optional TCA are asymmetric (`tca_blk_get_typec_switch()` returns `NULL` on switch registration failure, not `ERR_PTR`). Several init/power loops rely on strict register ordering and microsecond delays. The “all defaults” check in `imx8m_phy_tune()` uses bitwise `&` against sentinel `0xffffffff`, which works but is non-obvious.

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8qm-hsio.c`
- Purpose: PHY provider for i.MX8QM/QXP HSIO SERDES lanes, multiplexed between PCIe and SATA. It configures per-lane clocks, mode routing, resets, PLL readiness, LTSSM gating, and shared pre-configuration for multi-lane topologies.
- Important symbols/configuration: `struct imx_hsio_priv`, `struct imx_hsio_lane`, `imx_hsio_init()`, `imx_hsio_power_on/off()`, `imx_hsio_set_mode()`, `imx_hsio_set_speed()`, `imx_hsio_xlate()`. DT properties `fsl,hsio-cfg` and `fsl,refclk-pad-mode` steer muxing and pad clock direction.
- Dependencies/integration: Heavy `regmap` use over named MMIO regions (`phy`, `ctrl`, `misc`), bulk clocks per lane, generic PHY core with phandle args `[idx, phy_type, ctrl_index]`, and `dt-bindings/phy/phy-imx8-pcie.h` / `phy.h`.
- Risks/study notes: `open_cnt` serializes shared configuration, so callers on multiple lanes depend on correct balanced power transitions. Lane-to-controller mapping is SoC-specific and encoded in control/PHY offsets; wrong phandle args can silently target the wrong slice. Polling timeouts guard PM reset clear, PMA ready, and TX PLL lock.

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8qm-lvds-phy.c`
- Purpose: Dual-channel Mixel LVDS PHY driver for i.MX8QM. It supports master/slave paired channels, LVDS mode validation, clock programming, channel enablement, PLL lock polling, and runtime PM-based power gating.
- Important symbols/configuration: `struct mixel_lvds_phy_priv`, `struct mixel_lvds_phy`, `mixel_lvds_phy_validate()`, `mixel_lvds_phy_configure()`, `mixel_lvds_phy_power_on/off()`, `mixel_lvds_phy_check_slave()`. Key constraints are 7/10 bits-per-lane, 3/4 lanes, and differential clock rate within 25-165 MHz.
- Dependencies/integration: Backed by a parent syscon regmap, one shared reference clock, generic PHY LVDS configure/validate ops, and runtime PM callbacks that toggle `PD` plus init fields.
- Risks/study notes: The driver assumes master configuration is cached before slave validation. Companion-channel coordination is explicit: a master powers the slave when `is_slave` is set on the other instance. Runtime PM reset/init behavior matters because probe performs a POR-like reset through `mixel_lvds_phy_reset()`.

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-lynx-28g.c`
- Purpose: Layerscape Lynx 28G multi-lane Ethernet SERDES PHY driver. It reads existing PLL/lane wiring, exposes per-lane PHYs, supports mode switching among SGMII/1000BASE-X, 10GBase-R, and USXGMII, and periodically repairs CDR lock loss.
- Important symbols/configuration: `struct lynx_28g_priv`, `struct lynx_28g_pll`, `struct lynx_28g_lane`, `lynx_28g_proto_conf[]`, `lynx_28g_set_mode()`, `lynx_28g_validate()`, `lynx_28g_pll_read_configuration()`, `lynx_28g_cdr_lock_check()`. PCCR/PCVT helpers manage protocol-converter side effects.
- Dependencies/integration: Uses generic PHY with Ethernet `set_mode`/`validate`, OF child lanes or a flat 8-lane fallback, direct MMIO access, and delayed work on `system_power_efficient_wq`. Integration is tightly coupled to existing boot firmware lane/PLL setup.
- Risks/study notes: Busy-wait loops for lane reset/halt completion have no timeout. Only some lane modes are supported even though register definitions cover more protocols. The driver mutates shared protocol converter registers under a spinlock; mixed consumers on the same SoC would be fragile.

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-samsung-hdmi.c`
- Purpose: i.MX8MP Samsung HDMI 2.0 PHY clock/PLL driver. It doubles as a clock provider, choosing or calculating PHY PLL dividers for requested pixel clocks and programming the PHY over APB-style byte registers.
- Important symbols/configuration: `struct phy_config`, `phy_pll_cfg[]`, `calculated_phy_pll_cfg`, `fsl_samsung_hdmi_phy_find_pms()`, `fsl_samsung_hdmi_phy_find_settings()`, `fsl_samsung_hdmi_phy_configure()`, and `phy_clk_ops`. `cur_cfg` caches the active rate for resume/recalc.
- Dependencies/integration: Uses APB and ref clocks, runtime PM, device-tree clock provider registration via `of_clk_add_hw_provider()`, and polling for `REG34_PLL_LOCK`. Consumers request `hdmi_pclk` rather than a generic PHY handle.
- Risks/study notes: `fsl_samsung_hdmi_phy_lookup_rate()` assumes the lookup loop found at least one entry; rate-range guards in `find_settings()` are what keep it safe. Integer-divider PMS search is approximate and constrained by undocumented/partially documented PLL rules. Resume replays the last configuration.

## `sources/bpf-next/drivers/phy/hisilicon/Kconfig`
- Purpose: Build-time menu for HiSilicon PHY drivers across USB, PCIe, SATA, COMBPHY, and INNO USB2 blocks.
- Important symbols/configuration: `PHY_HI6220_USB`, `PHY_HI3660_USB`, `PHY_HI3670_USB`, `PHY_HI3670_PCIE`, `PHY_HISTB_COMBPHY`, `PHY_HISI_INNO_USB2`, `PHY_HIX5HD2_SATA`. Most select `GENERIC_PHY`; several also select `MFD_SYSCON`.
- Dependencies/integration: Encodes architecture gates (`ARCH_HISI`, `ARCH_HIX5HD2`, `ARM64`), `COMPILE_TEST`, and minimal HW prerequisites like `HAS_IOMEM` or `OF`.
- Risks/study notes: The Kconfig shows which drivers are syscon-backed and which are memory-mapped only. `PHY_HISI_INNO_USB2` is broader (`ARCH_HISI || COMPILE_TEST`) than some other entries, reflecting reuse across more SoCs.

## `sources/bpf-next/drivers/phy/hisilicon/Makefile`
- Purpose: Object list mapping HiSilicon PHY Kconfig symbols to source files.
- Important symbols/configuration: Straight `obj-$(CONFIG_...) += ...` bindings for seven drivers.
- Dependencies/integration: Confirms module/object names and build granularity; useful for tracing which Kconfig entry owns which C file.
- Risks/study notes: No surprises here; this file is the authoritative source for compilation wiring within this subdirectory.

## `sources/bpf-next/drivers/phy/hisilicon/phy-hi3660-usb3.c`
- Purpose: USB 3.0 PHY provider for Hi3660. It sequences syscon-managed resets, clocks, isolation, fake VBUS valid, and vendor eye-diagram tuning.
- Important symbols/configuration: `struct hi3660_priv`, `hi3660_phy_init()`, `hi3660_phy_exit()`, `HI3660_USB_DEFAULT_PHY_PARAM`. DT property `hisilicon,eye-diagram-param` overrides the default tuning value.
- Dependencies/integration: Requires multiple syscon regmaps (`pericrg`, `pctrl`, parent OTG BC node), generic PHY, and subnode placement under the USB BC syscon node.
- Risks/study notes: The driver only implements `.init`/`.exit`; power management is effectively delegated to surrounding blocks. The sequence is register-heavy and timing-sensitive, especially reset deassert and fake VBUS staging.

## `sources/bpf-next/drivers/phy/hisilicon/phy-hi3670-pcie.c`
- Purpose: PCIe PHY driver for Kirin 970. It controls PLL setup, power/clock/isolation sequencing, NOC idle state, eye parameters, and PHY/controller interaction through both direct MMIO and regmaps owned elsewhere.
- Important symbols/configuration: `struct hi3670_pcie_phy`, `hi3670_pcie_phy_power_on/off()`, `hi3670_pcie_pll_init()`, `hi3670_pcie_pll_ctrl()`, `hi3670_pcie_natural_cfg()`, `hi3670_pcie_noc_power()`, `hi3670_pcie_set_eyeparam()`. DT property `hisilicon,eye-diagram-param` provides five optional tuning values.
- Dependencies/integration: Pulls syscon regmaps by compatible string, several clocks, direct MMIO, and at init dynamically looks up the sibling PCIe controller device to borrow the APB regmap. Built-in platform driver indicates early/always-present usage.
- Risks/study notes: Cross-driver dependency on the PCIe controller probe is a major integration constraint. `power_off()` intentionally does not disable all clocks because of known critical-clock issues, so shutdown is incomplete by design. Several loops/polls use short fixed timeouts; failures imply platform sequencing bugs, not just local misconfig.

## `sources/bpf-next/drivers/phy/hisilicon/phy-hi3670-usb3.c`
- Purpose: USB 3.1 PHY provider for Kirin 970 with explicit USB3 CR-bus access, TCA setup, refclk source selection, fake VBUS signaling, and vendor TX boost/eye tuning.
- Important symbols/configuration: `struct hi3670_priv`, CR helpers `hi3670_phy_cr_read/write()`, `hi3670_config_phy_clock()`, `hi3670_config_tca()`, `hi3670_phy_set_params()`, `hi3670_phy_init()/exit()`. DT properties `hisilicon,eye-diagram-param` and `hisilicon,tx-vboost-lvl` override defaults.
- Dependencies/integration: Uses four syscon/regmap domains (`peri_crg`, `pctrl`, `sctrl`, parent `usb31misc`), generic PHY, and assumes the PHY node is a child of the USB3 OTG BC syscon node.
- Risks/study notes: CR-bus operations rely on repeated manual clock pulses and ACK polling; timeout handling is present but retries are limited. Clock-source selection depends on deep-sleep status (`USB_CLK_SELECTED`) and can flip between ABB and pad reference paths.

## `sources/bpf-next/drivers/phy/hisilicon/phy-hi6220-usb.c`
- Purpose: Minimal Hi6220 USB PHY driver using a peripheral syscon to reset the block and toggle basic OTG/VBUS/suspend bits.
- Important symbols/configuration: `struct hi6220_priv`, `hi6220_phy_init()`, `hi6220_phy_setup()`, `EYE_PATTERN_PARA`. The driver’s `.init` is effectively “start,” and `.exit` powers the PHY down into `SIDDQ`.
- Dependencies/integration: Single syscon phandle `hisilicon,peripheral-syscon`, generic PHY provider, no clocks or regulators.
- Risks/study notes: Very small surface area; behavior is dominated by magic register constants. Because `hi6220_phy_init()` is called in probe, reset is applied once before any PHY consumer interaction.

## `sources/bpf-next/drivers/phy/hisilicon/phy-hisi-inno-usb2.c`
- Purpose: Driver for HiSilicon INNO USB2 PHY blocks with up to two UTMI ports. It programs internal test-port registers, manages a shared POR reset/clock, and exposes one PHY per child node.
- Important symbols/configuration: `struct hisi_inno_phy_priv`, `struct hisi_inno_phy_port`, `hisi_inno_phy_write_reg()`, `hisi_inno_phy_setup()`, `hisi_inno_phy_init()/exit()`. Match data differentiates `PHY_TYPE_0` and `PHY_TYPE_1` bit layouts.
- Dependencies/integration: Needs one MMIO region, a reference clock, one shared POR reset, and per-child UTMI resets obtained from child nodes. Each created PHY is marked 8-bit wide with `phy_set_bus_width()`.
- Risks/study notes: Probe silently supports only the first two child ports and warns beyond that. Shared clock/POR are toggled per-PHY init/exit, so concurrent multi-port consumers could contend unless upper layers serialize use.

## `sources/bpf-next/drivers/phy/hisilicon/phy-histb-combphy.c`
- Purpose: HiSilicon STB combo PHY supporting SATA, PCIe, or USB3 by programming a mode-select syscon and a small set of nano-PHY vendor registers.
- Important symbols/configuration: `struct histb_combphy_priv`, `struct histb_combphy_mode`, `histb_combphy_set_mode()`, `nano_register_write()`, `histb_combphy_xlate()`. DT may either fix the mode (`hisilicon,fixed-mode`) or describe selectable bits (`hisilicon,mode-select-bits`).
- Dependencies/integration: Uses MMIO plus parent syscon regmap, reference clock, POR reset, generic PHY, and phandle args carrying `PHY_TYPE_*`.
- Risks/study notes: Selectable and fixed-mode DT properties are mutually exclusive and enforced. The mode is stored in shared driver state during xlate, so multiple consumers requesting different modes would conflict by design.

## `sources/bpf-next/drivers/phy/hisilicon/phy-hix5hd2-sata.c`
- Purpose: SATA PHY init routine for HiSilicon HIX5HD2. It optionally powers the PHY through a syscon bit, resets the PHY, and loads static amplitude/pre-emphasis/speed-mode settings.
- Important symbols/configuration: `struct hix5hd2_priv`, `hix5hd2_sata_phy_init()`, `hisilicon,power-reg` DT property, hard-coded `MPLL_MULTIPLIER_*`, amplitude, and pre-emphasis constants.
- Dependencies/integration: Mostly direct MMIO; optional peripheral syscon is only used for a platform-specific power-enable bit. Exposed as a simple generic PHY.
- Risks/study notes: The driver performs only init, not exit/power-off. Speed-mode sequencing toggles through GEN1/GEN3/GEN2 states with sleeps; this looks vendor-prescribed and is worth preserving exactly.

## `sources/bpf-next/drivers/phy/ingenic/Kconfig`
- Purpose: Single Kconfig entry for Ingenic USB PHY support.
- Important symbols/configuration: `PHY_INGENIC_USB` depends on `MIPS || COMPILE_TEST`, `USB_SUPPORT`, and `HAS_IOMEM`; selects `GENERIC_PHY`.
- Dependencies/integration: Signals that the implementation is platform USB-only and intended for JZ/X-series SoCs.
- Risks/study notes: Broad single-symbol coverage means SoC differentiation happens entirely in the driver’s OF match table.

## `sources/bpf-next/drivers/phy/ingenic/Makefile`
- Purpose: Builds `phy-ingenic-usb.o` when `CONFIG_PHY_INGENIC_USB` is enabled.
- Important symbols/configuration: One-to-one mapping from Kconfig symbol to object file.
- Dependencies/integration: Confirms there is a single consolidated driver for all supported Ingenic USB PHY variants.
- Risks/study notes: None beyond the coarse build granularity.

## `sources/bpf-next/drivers/phy/ingenic/phy-ingenic-usb.c`
- Purpose: Multi-SoC Ingenic USB PHY driver covering several JZ/X chips with per-SoC register presets and shared power/clock/regulator/mode handling.
- Important symbols/configuration: `struct ingenic_soc_info`, SoC init hooks (`jz4770_usb_phy_init`, `x1830_usb_phy_init`, etc.), shared ops `ingenic_usb_phy_init/exit/power_on/power_off/set_mode`. `set_mode()` toggles host/device/OTG behavior through `USBPCR` bits.
- Dependencies/integration: Needs one MMIO region, one clock, one `vcc` regulator, and OF match data that supplies the SoC-specific init function.
- Risks/study notes: The per-SoC init routines program quite different semantics into the same register block, so match-data correctness is essential. `ingenic_usb_phy_exit()` disables the regulator even though `power_off()` also does; upper-layer call ordering matters to avoid imbalance.

## `sources/bpf-next/drivers/phy/intel/Kconfig`
- Purpose: Build-time selection for Intel Keem Bay and Lightning Mountain PHY drivers.
- Important symbols/configuration: `PHY_INTEL_KEEMBAY_EMMC`, `PHY_INTEL_KEEMBAY_USB`, `PHY_INTEL_LGM_COMBO`, `PHY_INTEL_LGM_EMMC`. Keem Bay entries select `REGMAP_MMIO`; LGM combo selects `MFD_SYSCON`, `REGMAP`, and `GENERIC_PHY`.
- Dependencies/integration: Distinguishes ARM Keem Bay vs x86/COMPILE_TEST Lightning Mountain platforms and indicates whether drivers are modular or built-in bools.
- Risks/study notes: `PHY_INTEL_LGM_COMBO` is `bool`, not `tristate`, so it cannot be built as a module.

## `sources/bpf-next/drivers/phy/intel/Makefile`
- Purpose: Maps Intel PHY Kconfig symbols to object files.
- Important symbols/configuration: Four `obj-$(CONFIG_...)` lines for Keem Bay eMMC/USB and LGM combo/eMMC.
- Dependencies/integration: Establishes separate compilation units for USB/eMMC/combo PHY support.
- Risks/study notes: None; standard build glue.

## `sources/bpf-next/drivers/phy/intel/phy-intel-keembay-emmc.c`
- Purpose: Keem Bay eMMC PHY power-control driver. It configures analog power-up, calibration, DLL frequency selection based on the current eMMC clock, and DLL readiness polling.
- Important symbols/configuration: `struct keembay_emmc_phy`, `keembay_emmc_phy_power()`, `keembay_emmc_phy_power_on/off()`, `keembay_emmc_phy_init()/exit()`, `FREQSEL_*`. The optional `emmcclk` is acquired lazily during `.init`.
- Dependencies/integration: Uses MMIO-backed `regmap`, generic PHY, and a clock produced by the SDHCI side, explicitly to avoid circular probe dependencies.
- Risks/study notes: DLL lock timing is deliberately very tolerant due to observed long-tail hardware behavior. Unsupported/high clock rates only warn and fall back to a default freq selector, so validation is weak.

## `sources/bpf-next/drivers/phy/intel/phy-intel-keembay-usb.c`
- Purpose: Keem Bay USB PHY driver that powers up the USB subsystem clocks, releases PHY/core reset, waits for SRAM init completion, and readies the DWC3 core.
- Important symbols/configuration: `struct keembay_usb_phy`, `keembay_usb_clocks_on()`, `keembay_usb_core_off/on()`, `keembay_usb_phys_on()`, `keembay_usb_phy_init()`. The probe path already enables subsystem clocks and core reset release before consumers run.
- Dependencies/integration: Two MMIO-backed regmaps (`cpr-apb-base`, `slv-apb-base`), generic PHY, DWC3/core side effects, and register polling for `PHY0_SRAM_INIT_DONE_MASK`.
- Risks/study notes: The driver has only `.init`; no matching power-off path is implemented. Probe mutates global USB subsystem state, so the PHY is not an isolated per-consumer resource.

## `sources/bpf-next/drivers/phy/intel/phy-intel-lgm-combo.c`
- Purpose: Lightning Mountain ComboPHY driver handling PCIe, XPCS/RXAUI, or SATA modes across one or two internal PHY slices, including aggregation/dual-lane mode and optional RX adaptation calibration.
- Important symbols/configuration: `struct intel_combo_phy`, `struct intel_cbphy_iphy`, `intel_cbphy_set_mode()`, `intel_cbphy_init()/exit()`, `intel_cbphy_calibrate()`, `intel_cbphy_fwnode_parse()`. Fwnode properties `intel,phy-mode`, `intel,aggregation`, `intel,syscfg`, and `intel,hsio` define topology.
- Dependencies/integration: Requires syscfg/hsiocfg regmaps referenced from firmware, clock/reset controls, app/core MMIO windows, and generic PHY instances created per internal slice. PCIe mode also controls pad refclk gating via shared syscfg bits.
- Risks/study notes: Shared `init_cnt` and the aggregated-mode helper mean one consumer can implicitly manipulate the second lane. The mode is fixed per ComboPHY instance from firmware, not dynamically per xlate request. Calibration only applies to XPCS mode.

## `sources/bpf-next/drivers/phy/intel/phy-intel-lgm-emmc.c`
- Purpose: Intel Lightning Mountain eMMC PHY driver, conceptually similar to the Keem Bay one but using syscon-backed chiptop registers instead of local MMIO regmap.
- Important symbols/configuration: `struct intel_emmc_phy`, `intel_emmc_phy_power()`, `intel_emmc_phy_power_on/off()`, `FRQSEL_*`, `DR_TY_SHIFT()`, `OTAPDLYSEL_SHIFT()`. The optional `emmcclk` is acquired in `.init`.
- Dependencies/integration: Uses a syscon phandle `intel,syscon`, generic PHY, and an external clock provider from the eMMC controller.
- Risks/study notes: Frequency selection is a coarse quotient of clock / 50 MHz and clamps above 150 MHz while only warning. Like Keem Bay, long DLL lock polling reflects unstable/slow hardware behavior.

## `sources/bpf-next/drivers/phy/lantiq/Kconfig`
- Purpose: Kconfig menu for Lantiq/Intel USB2 and PCIe PHY support on XWAY/VRX200/ARX300 families.
- Important symbols/configuration: `PHY_LANTIQ_VRX200_PCIE` and `PHY_LANTIQ_RCU_USB2`; both select `GENERIC_PHY`, and the PCIe entry also selects `REGMAP_MMIO`.
- Dependencies/integration: Architecture and OF/HAS_IOMEM gates mirror the SoC families supported by the corresponding drivers.
- Risks/study notes: The Kconfig help text already hints that the PCIe PHY is family-specific and that USB2 is RCU-module based.

## `sources/bpf-next/drivers/phy/lantiq/Makefile`
- Purpose: Build wiring for the two Lantiq PHY drivers.
- Important symbols/configuration: `phy-lantiq-rcu-usb2.o` and `phy-lantiq-vrx200-pcie.o`.
- Dependencies/integration: One source per Kconfig symbol.
- Risks/study notes: None.

## `sources/bpf-next/drivers/phy/lantiq/phy-lantiq-rcu-usb2.c`
- Purpose: USB 1.1/2.0 PHY driver for Lantiq XWAY-family SoCs using the RCU/syscon block for host-mode and analog tuning control.
- Important symbols/configuration: `struct ltq_rcu_usb2_priv`, `struct ltq_rcu_usb2_bits`, per-SoC bitfield tables, `ltq_rcu_usb2_phy_init()`, `ltq_rcu_usb2_phy_power_on/off()`, `ltq_rcu_usb2_of_parse()`.
- Dependencies/integration: Parent syscon regmap, clock gate named `phy`, shared `ctrl` reset, optional `phy` reset, and OF-register-derived offsets for the PHY and optional ANA CFG1 registers.
- Risks/study notes: Register offsets are parsed from `reg` cells rather than fixed macros, so DT correctness is critical. Endianness bits are forced to host big-endian mode for DMA-facing logic, which is a platform contract rather than generic USB behavior.

## `sources/bpf-next/drivers/phy/lantiq/phy-lantiq-vrx200-pcie.c`
- Purpose: PCIe PHY driver for Lantiq VRX200/ARX300, configuring PLL/analog settings, enabling clocks, handling resets, and applying vendor workarounds after PLL lock.
- Important symbols/configuration: `struct ltq_vrx200_pcie_phy_priv`, `ltq_vrx200_pcie_phy_common_setup()`, `pcie_phy_36mhz_mode_setup()`, `ltq_vrx200_pcie_phy_wait_for_pll()`, `ltq_vrx200_pcie_phy_apply_workarounds()`, `ltq_vrx200_pcie_phy_xlate()`. Only `LANTIQ_PCIE_PHY_MODE_36MHZ` is implemented.
- Dependencies/integration: Uses one MMIO range exposed via 8-bit/16-bit `regmap`, an RCU syscon phandle, two clocks (`pdi`, `phy`), separate PHY/PCIe resets, and DT properties describing the RCU endian register location/mask.
- Risks/study notes: Mode support is intentionally incomplete; all SSC/25/100 MHz variants return `-EINVAL`. Post-lock workaround writes are highly vendor-specific and repeated in loops, so they are likely silicon errata handling rather than tunable policy.

## `sources/bpf-next/drivers/phy/marvell/Kconfig`
- Purpose: Kconfig menu for Marvell PHY drivers across Armada, Berlin, MVEBU, PXA/MMP, and related SoCs.
- Important symbols/configuration: This subset includes `ARMADA375_USBCLUSTER_PHY`, `PHY_MVEBU_A38X_COMPHY`, plus many other non-shown source files. Options mix `bool`, `tristate`, defaults tied to architecture, and selects such as `GENERIC_PHY`.
- Dependencies/integration: Shows which PHY families depend on OF, USB common layers, SMCCC, or specific Marvell SoC families.
- Risks/study notes: The directory is broad; Kconfig is the quickest map from SoC family to driver style (cluster PHY, comphy, UTMI, SATA, etc.).

## `sources/bpf-next/drivers/phy/marvell/Makefile`
- Purpose: Build glue for Marvell PHY drivers.
- Important symbols/configuration: Maps many Kconfig symbols to objects; for the visible sources, `phy-armada375-usb2.o` and `phy-armada38x-comphy.o` are relevant.
- Dependencies/integration: Confirms object naming and shows this directory houses multiple unrelated PHY families.
- Risks/study notes: Useful when searching for object/module names or determining whether a driver is split by protocol or shared-comphy family.

## `sources/bpf-next/drivers/phy/marvell/phy-armada375-usb2.c`
- Purpose: Armada 375 USB cluster PHY selector. It does not tune a PHY directly; it switches the shared cluster control bit so the single underlying USB2 PHY is routed for USB2 or USB3 controller usage.
- Important symbols/configuration: `struct armada375_cluster_phy`, `armada375_usb_phy_init()`, `armada375_usb_phy_xlate()`, `USB2_PHY_CONFIG_DISABLE`. Xlate interprets phandle args as `PHY_TYPE_USB2` or `PHY_TYPE_USB3`.
- Dependencies/integration: One MMIO register block, generic PHY, DT phandle consumers that declare which controller type wants the shared PHY.
- Risks/study notes: Only one consumer/mode is allowed. The driver enforces this at xlate time and returns `-EBUSY` for a second USB2 claimant but `-ENODEV` for USB3 because that path is optional in common consumers.

## `sources/bpf-next/drivers/phy/marvell/phy-armada38x-comphy.c`
- Purpose: Armada 38x common PHY driver for Ethernet SerDes lanes, focused on switching GBE-capable lanes between SGMII/1000BASE-X and 2500BASE-X-like speeds by reprogramming generation values.
- Important symbols/configuration: `struct a38x_comphy`, `struct a38x_comphy_lane`, `gbe_mux[][]`, `a38x_comphy_set_mode()`, `a38x_comphy_xlate()`, `a38x_comphy_poll()`. `COMPHY_SELECTOR` must already map the lane to the requested GBE port.
- Dependencies/integration: Direct MMIO, optional `conf` region to gate per-port configuration bits, OF child PHY nodes with `reg`, and phandle args identifying the GBE port.
- Risks/study notes: The driver only supports Ethernet mode changes and assumes firmware/boot setup already muxed the lane for GBE. Xlate rejects incompatible lane/port mappings based on `COMPHY_SELECTOR`, so topology issues surface early.
