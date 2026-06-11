## `sources/bpf-next/drivers/phy/ti/phy-am654-serdes.c`
- Purpose: TI AM654x SERDES/PHY driver for PCIe and USB3, exposing one generic PHY plus three derived clock outputs; `serdes_am654_xlate()` also multiplexes lane function selection through a mux consumer and marks the block busy.
- Key symbols: `struct serdes_am654`, `serdes_am654_reg_fields[]`, `serdes_am654_pcie_init()`, `serdes_am654_usb3_init()`, PLL/TX/RX helpers, and custom clock mux logic via `serdes_am654_clk_mux_*()` backed by `serdes_am654_mux_table`.
- Dependencies/integration/risk: depends on regmap/regmap-field, syscon, mux, common PHY, DT clock provider, runtime PM; probe wires clocks from `clock-output-names` and `ti,serdes-clk`. Risks are heavy magic register programming for USB3, single-user `busy` policy, no rollback if `power_on()` enables PLL then TX/RX fails, and clock-parent search correctness depends entirely on `serdes_am654_mux_table` completeness.

## `sources/bpf-next/drivers/phy/ti/phy-da8xx-usb.c`
- Purpose: dual-PHY driver for TI DA8xx USB1.1 and USB2.0 blocks; exposes two PHY instances and controls suspend/power bits in CFGCHIP2 plus OTG mode override for USB2.
- Key symbols: `struct da8xx_usb_phy`, `da8xx_usb11_phy_power_on/off()`, `da8xx_usb20_phy_power_on/off()`, `da8xx_usb20_phy_set_mode()`, runtime PM callbacks toggling `CFGCHIP2_PHYPWRDN`, `CFGCHIP2_OTGPWRDN`, and waiting for `CFGCHIP2_PHYCLKGD`.
- Dependencies/integration/risk: depends on cfgchip syscon/regmap, two clocks (`usb1_clk48`, `usb0_clk48`), generic PHY framework, and optional non-DT lookup fallback via `phy_create_lookup()`. Notable risk is the asymmetric runtime-PM interaction where USB1.1 pins USB2.0 power via `pm_runtime_get_sync()` with limited error handling, and runtime PM is intentionally forbidden by default so power behavior depends on userspace/sysfs policy.

## `sources/bpf-next/drivers/phy/ti/phy-dm816x-usb.c`
- Purpose: DM816x USB PHY wrapper bridging old `usb_phy` OTG state and generic PHY init/runtime PM; mostly programs syscon bits and tune values rather than full power sequencing.
- Key symbols: `struct dm816x_usb_phy`, `dm816x_usb_phy_init()`, runtime suspend/resume toggling `usb_ctrl` bits per `instance`, and embedded `struct usb_phy phy` with `usb_otg` callbacks.
- Dependencies/integration/risk: depends on a `syscon` phandle, `refclk`, generic PHY, legacy `usb_add_phy_dev()`, and DT resource layout to infer `instance` from `usbphy_ctrl`. Risks are hardware-revision caveats called out in comments, minimal validation around reserved/shared `usb_ctrl`, and runtime PM code using `clk_enable/disable` after a one-time `clk_prepare()` in probe.

## `sources/bpf-next/drivers/phy/ti/phy-gmii-sel.c`
- Purpose: TI CPSW PHY-interface mode selector; it does not drive an external PHY, but programs SoC control/syscon bits so each Ethernet port runs MII/RMII/RGMII/SGMII/QSGMII/USXGMII as supported.
- Key symbols: `phy_gmii_sel_mode()`, per-SoC `phy_gmii_sel_soc_data`, per-port regfield tables, `phy_gmii_sel_of_xlate()`, and resume-time restoration in `phy_gmii_sel_resume_noirq()`.
- Dependencies/integration/risk: integrates through regmap/regmap-field, DT match data, `ti,qsgmii-main-ports`, and PHY provider translation arguments; some SoCs derive port count and base offset from OF address data. Risks include mode support varying sharply by compatible, fixed-TX-delay SoCs rejecting RGMII ID modes, and resume restore relying only on cached `phy_if_mode` rather than a fuller hardware state snapshot.

## `sources/bpf-next/drivers/phy/ti/phy-j721e-wiz.c`
- Purpose: wrapper/controller around Cadence/TI SERDES on J721E-family SoCs; it owns reset routing, lane mode setup, clock mux/divider export, optional Type-C lane swapping, and then instantiates the child `serdes` platform device.
- Key symbols: `struct wiz`, `wiz_regfield_init()`, `wiz_init()`, `wiz_mode_select()`, `wiz_clock_probe()/wiz_clock_register()`, reset-controller ops `wiz_phy_reset_assert/deassert()`, and SoC-specific `struct wiz_data` variants controlling register fields and clock topology.
- Dependencies/integration/risk: depends on regmap, syscon SCM, reset controller, clocks, GPIO `typec-dir`, DT child nodes, runtime PM, and OF clock providers. High-risk areas are dense SoC-specific register field selection, split clock-control paths between direct regmap and SCM override, lane-type inference from child `serdes` subnodes, and suspend/resume re-init that may disturb state if firmware/other drivers also touch WIZ settings.

## `sources/bpf-next/drivers/phy/ti/phy-omap-control.c`
- Purpose: control-module helper driver exposing exported APIs to other TI PHY drivers for power sequencing, OTG mailbox signaling, and PCIe PCS delay programming.
- Key symbols: exported functions `omap_control_pcie_pcs()`, `omap_control_phy_power()`, `omap_control_usb_set_mode()`, plus match-time `omap_control_phy_type` selection in probe.
- Dependencies/integration/risk: integrates through named MMIO resources (`power`, `otghs_control`, `pcie_pcs`) and optional `sys_clkin` for PIPE3/PCIe clock-frequency encoding. Risk is that this is a shared service layer with side-effect APIs rather than a standalone PHY provider, so callers must match the correct `type`; unsupported types mostly log and return, making misuse easy to miss.

## `sources/bpf-next/drivers/phy/ti/phy-omap-usb2.c`
- Purpose: TI OMAP/DRA/AM USB2 PHY driver combining generic PHY, legacy `usb_phy`, optional comparator hooks, and multiple power-control backends (`syscon-phy-power` or control module device).
- Key symbols: `struct omap_usb`, flags like `OMAP_USB2_CALIBRATE_FALSE_DISCONNECT` / `OMAP_USB2_DISABLE_CHRG_DET`, `omap_usb_init()/exit()`, `omap_usb_power_on/off()`, `omap_usb2_set_comparator()`, and per-compatible `usb_phy_data`.
- Dependencies/integration/risk: depends on clocks (`wkupclk`, optional `refclk`), syscon or `ctrl-module`, runtime PM, `usb_add_phy_dev()`, and OF match data; `omap_usb2_init_errata()` adds AM65x SR1.0 charger-detect workaround based on SoC revision. Risks are mixed legacy/new PHY APIs, fallback to old DT clock names, and power control split across syscon or helper driver, which complicates debugging.

## `sources/bpf-next/drivers/phy/ti/phy-ti-pipe3.c`
- Purpose: TI PIPE3 PHY driver for USB3, SATA, and PCIe; it programs DPLL parameters, RX calibration/tuning, and power-control bits, with different data tables per protocol.
- Key symbols: `struct ti_pipe3`, DPLL maps `dpll_map_usb[]` / `dpll_map_sata[]`, protocol `pipe3_data`, `ti_pipe3_dpll_program()`, `ti_pipe3_calibrate()`, `ti_pipe3_init()/exit()`, and syscon discovery in `ti_pipe3_get_sysctrl()`.
- Dependencies/integration/risk: depends on named MMIO regions (`pll_ctrl`, `phy_rx`, `phy_tx`), clocks (`refclk`, `wkupclk`, `sysclk`, PCIe-only helper clocks), syscon phandles for power/PCS/pllreset, runtime PM, and optional control-module fallback. Risks are protocol-specific sequencing subtleties, hard-coded tuning values from TRMs, SATA errata handling that intentionally leaves refclk on and may skip DPLL idle, and PCIe calibration only after power-on.

## `sources/bpf-next/drivers/phy/ti/phy-tusb1210.c`
- Purpose: ULPI PHY driver for TI TUSB1210/TUSB1211, handling reset/CS GPIO power sequencing, ULPI OTG mode configuration, optional eye-diagram register tuning, and optional charger-detection state machine on TUSB1211.
- Key symbols: `struct tusb1210`, `tusb1210_power_on/off()`, `tusb1210_set_mode()`, `tusb1210_probe_charger_detect()`, delayed-work state machine `tusb1210_chg_det_work()`, and vendor registers `TUSB1210_VENDOR_SPECIFIC2` / `TUSB1211_*`.
- Dependencies/integration/risk: depends on ULPI bus ops, optional GPIOs, PHY core mutex for serialized ULPI access, optional power-supply framework, and parent runtime PM during charger detection. Risks are charger detection relying on a hard-coded charger power-supply name list, repeated reset-based recovery on ULPI errors, and stateful restoration of `OTG_CTRL`/vendor register values after detection.

## `sources/bpf-next/drivers/phy/ti/phy-twl4030-usb.c`
- Purpose: TWL4030 USB transceiver driver integrating regulators, ULPI/I2C register access, IRQ-driven VBUS/ID detection, runtime PM, and old `usb_phy`/MUSB OTG mailbox behavior.
- Key symbols: `struct twl4030_usb`, register access helpers with write-verify retry, `twl4030_usb_irq()`, `twl4030_usb_linkstat()`, runtime/system PM callbacks, LDO init `twl4030_usb_ldo_init()`, and sysfs attribute `vbus`.
- Dependencies/integration/risk: depends on TWL I2C/MFD services, three regulators, MUSB mailbox API, runtime PM autosuspend, IRQs, optional OF/pdata `usb_mode`, and generic PHY provider registration. Risks are legacy complexity, many side effects during suspend/resume, mailbox delivery retry state via `musb_mailbox_pending`, and I2C clock-gating interactions that comments indicate are timing-sensitive.

## `sources/bpf-next/drivers/phy/xilinx/Kconfig`
- Purpose: adds `CONFIG_PHY_XILINX_ZYNQMP` as the build gate for the ZynqMP GT PHY driver.
- Key configuration: `tristate`, depends on `ARCH_ZYNQMP || COMPILE_TEST`, selects `GENERIC_PHY`, and help text scopes it to ZynqMP High Speed Gigabit Transceiver support.
- Integration/risk/study notes: enabling this symbol is the only visible entry point for `phy-zynqmp.o`; `COMPILE_TEST` keeps it buildable off-target, but runtime usability still assumes ZynqMP-specific DT/resources.

## `sources/bpf-next/drivers/phy/xilinx/Makefile`
- Purpose: wires the Xilinx PHY object into the kernel build.
- Key configuration: `obj-$(CONFIG_PHY_XILINX_ZYNQMP) += phy-zynqmp.o`.
- Integration/risk/study notes: trivial but important linkage point; module/object presence is wholly controlled by the single Kconfig symbol, so missing driver build usually traces back to `CONFIG_PHY_XILINX_ZYNQMP`.

## `sources/bpf-next/drivers/phy/xilinx/phy-zynqmp.c`
- Purpose: Xilinx ZynqMP GT driver covering USB, SGMII, SATA, DP, and experimental PCIe, with one PHY object per lane and protocol/reference-clock chosen at OF xlate time.
- Key symbols: `struct xpsgtr_dev`, `struct xpsgtr_phy`, `xpsgtr_xlate()`, `xpsgtr_configure_pll()`, protocol-specific init helpers, DP configure hook `xpsgtr_phy_configure()`, suspend/resume save/restore of ICM and lane registers, and optional TX-termination workaround `xpsgtr_phy_tx_term_fix()`.
- Dependencies/integration/risk: depends on named MMIO resources (`serdes`, `siou`), optional reference clocks `ref0..ref3`, generic PHY/debugfs/runtime PM, and a 4-cell PHY specifier `(lane, type, instance, refclk)`. Risks include protocol/lane validation split between `xpsgtr_set_lane_type()` and `icm_matrix`, USB resume behavior that may skip `phy_init()`, and hard-coded SSC tables/DP voltage mappings that must match hardware requirements precisely.

## `sources/bpf-next/drivers/pinctrl/Kconfig`
- Purpose: top-level pinctrl subsystem menu and symbol graph, including core framework toggles plus all vendor driver entries.
- Key configuration: defines `PINCTRL`, `PINMUX`, `PINCONF`, generic helper symbols (`GENERIC_PINCTRL`, `GENERIC_PINCONF`, etc.), debug flag `DEBUG_PINCTRL`, and direct entries such as `PINCTRL_ZYNQMP`; includes many architecture sub-Kconfig files via `source`.
- Integration/risk/study notes: this file is the central dependency hub for pinctrl builds. Study the select/depend chains carefully: several drivers are `bool` while others are `tristate`, and some defaults are architecture- or firmware-dependent, which affects whether pinctrl pieces become built-in versus modules.

## `sources/bpf-next/drivers/pinctrl/Makefile`
- Purpose: build manifest for the pinctrl subsystem and all pinctrl driver subdirectories.
- Key configuration: always builds core files, conditionally builds framework parts (`pinmux.o`, `pinconf.o`, `pinctrl-generic.o`) and many vendor drivers/subdirs; debug builds add `-DDEBUG` via `subdir-ccflags-$(CONFIG_DEBUG_PINCTRL)`.
- Integration/risk/study notes: this is the implementation-side mirror of `drivers/pinctrl/Kconfig`. For this subset, notable hooks are `obj-$(CONFIG_PINCTRL_ZYNQMP) += pinctrl-zynqmp.o` and unconditional `obj-y += ti/` / `actions/`, meaning subdir inclusion can still be gated internally by their own Makefiles/Kconfig.

## `sources/bpf-next/drivers/pinctrl/actions/Kconfig`
- Purpose: Actions Semi OWL-family pinctrl Kconfig layer.
- Key configuration: base `PINCTRL_OWL` symbol selects pinmux/pinconf/gpiolib pieces, while SoC-specific `PINCTRL_S500`, `PINCTRL_S700`, and `PINCTRL_S900` depend on `PINCTRL_OWL` plus architecture/`COMPILE_TEST`.
- Integration/risk/study notes: this is hierarchical Kconfig: SoC drivers cannot exist without the common OWL layer. The symbols are `bool`, so they are always built-in when enabled, not modular.

## `sources/bpf-next/drivers/pinctrl/actions/Makefile`
- Purpose: object list for Actions Semi pinctrl drivers.
- Key configuration: `pinctrl-owl.o` is built from `CONFIG_PINCTRL_OWL`; `pinctrl-s500.o`, `pinctrl-s700.o`, and `pinctrl-s900.o` map directly to their SoC symbols.
- Integration/risk/study notes: straightforward build glue; useful when tracing which object should appear for a given OWL SoC Kconfig selection.
