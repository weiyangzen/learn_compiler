## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usbc.c`
- Purpose: Qualcomm QMP USB-C PHY driver covering USB3-only and USB3+DisplayPort combo PHYs. It binds SoC-specific register tables and lane offsets to generic PHY ops for USB and DP.
- Important symbols/config: `struct qmp_phy_cfg` is the core SoC description object; it carries init tables, register layouts, reset/regulator lists, DP callbacks, and optional swing/pre-emphasis tables. `struct qmp_usbc` is the live device state, including USB/DP PHY instances, clocks, resets, regulators, TCSR regmap, Type-C orientation, and init reference counts.
- Dependencies/integration: depends on QMP helper headers (`phy-qcom-qmp-common.h`, `phy-qcom-qmp*.h`), generic PHY, clocks, resets, regulators, `regmap`, runtime PM, and optional Type-C switch support. `qmp_usbc_probe()` parses either legacy child-node bindings or flat bindings, registers output clocks, exposes one or two PHYs, and selects SoC behavior via `of_match`.
- Runtime behavior: `qmp_usbc_com_init()/com_exit()` handle shared regulators/resets/clocks; `qmp_usbc_usb_power_on()/off()` programs USB serdes/lane/PCS tables and waits for `PHYSTATUS`; DP flow uses `qmp_usbc_dp_serdes_init()`, per-link-rate PLL tables, lane swing/pre-emphasis programming, AUX init, and custom link/pixel clocks.
- Risks/study notes: error handling is uneven in the DP path. `qmp_usbc_dp_power_on()` ignores return values from `qmp_usbc_dp_serdes_init()` and `cfg->configure_dp_phy()`, so link-rate/configuration failures can be dropped. USB disable and DP disable paths decrement init counters without guard checks. The file also documents an unresolved DP orientation-flip FIXME, so lane mapping for flipped DP mode is incomplete by design.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp.h`
- Purpose: umbrella QMP PHY register header that collects per-generation QSERDES/PCS register definitions and shared control-bit macros.
- Important symbols/config: includes generation-specific COM/TXRX/PCS headers from v2 through v8, plus PLL and shared-lane headers. Defines shared control bits such as `SW_RESET`, `SW_PWRDN`, `SERDES_START`, `PCS_START`, `PHYSTATUS`, autonomous-mode bits, and `IRQ_CLEAR`.
- Dependencies/integration: used by multiple Qualcomm PHY drivers to avoid duplicating common control semantics while keeping per-generation register offsets in separate headers.
- Risks/study notes: the file is purely declarative; behavioral differences are pushed into driver code and generation-specific headers. `PHYSTATUS` vs `PHYSTATUS_4_20` is an example where consumers must pick the right bit for the hardware generation.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qusb2.c`
- Purpose: Qualcomm QUSB2 USB2 PHY driver with SoC-specific register layouts, initialization tables, efuse tuning, DT overrides, and runtime PM/autoresume support.
- Important symbols/config: `struct qusb2_phy_cfg` selects init tables, register layouts, disable masks, PLL status bits, clock-scheme behavior, and efuse update rules. `struct override_params` holds DT-provided tuning overrides for impedance, HSTX trim, pre-emphasis, bias, charge, and disconnect threshold.
- Dependencies/integration: uses generic PHY, clocks, reset, regulators, optional TCSR syscon, and optional NVMEM cell for HSTX trim. `qusb2_phy_probe()` picks a SoC config from `qusb2_phy_of_match_table`, reads override properties, creates one PHY, and registers it with `of_phy_simple_xlate`.
- Runtime behavior: `qusb2_phy_init()` enables rails/clocks, resets the PHY, writes SoC init tables with layout-aware offsets, applies board overrides and efuse tuning, chooses single-ended vs differential refclk from TCSR, and verifies PLL/core-ready status. Runtime suspend/resume programs DP/DM wake interrupts and optional PLL override/autoresume bits.
- Risks/study notes: DT override values are accepted as raw `u32` and only masked at write time, so out-of-range board data is silently truncated. The init path is tightly coupled to platform register layouts and TCSR clock-scheme semantics; wrong match data or missing efuse assumptions will shift analog tuning rather than fail loudly.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-sgmii-eth.c`
- Purpose: Qualcomm DWMAC SGMII PHY driver for Ethernet SerDes operation on SA8775P-class hardware.
- Important symbols/config: two hard-coded calibration routines, `qcom_dwmac_sgmii_phy_init_1g()` and `qcom_dwmac_sgmii_phy_init_2p5g()`, program PLL/TX/RX/PCS blocks for 1.25 Gbps and 3.125 Gbps operation. Interface mode is tracked in `struct qcom_dwmac_sgmii_phy_data`.
- Dependencies/integration: uses `regmap` over MMIO, a single `sgmi_ref` clock, generic PHY `.set_mode/.validate/.calibrate`, and the QMP V5 PCS/QSERDES register headers.
- Runtime behavior: `power_on()` enables the reference clock then runs the calibration sequence for `PHY_INTERFACE_MODE_SGMII`, `1000BASEX`, or `2500BASEX`; readiness is checked via `regmap_read_poll_timeout()` on COM/PCS bits. `set_mode()` recalibrates in-place if the PHY is already powered.
- Risks/study notes: the driver is almost entirely magic-register programming with no reset/regulator management and only one compatible. Any register drift across SoC revisions would require a new sequence rather than parameterization. `power_off()` performs a minimal PCS reset sequence but does not restore full defaults.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-snps-femto-v2.c`
- Purpose: Qualcomm Synopsys FEMTO USB HS PHY v2 driver with clock/reset/regulator bring-up and DT-controlled analog override programming.
- Important symbols/config: `struct override_param_map` maps DT properties to register/bitfield encodings; `sc7280_snps_7nm_phy` is the visible override table set. `struct qcom_snps_hsphy` stores bulk clocks, reset, regulators, mode, and an `update_seq_cfg[]` list of pending override writes.
- Dependencies/integration: generic PHY, bulk clocks, reset, regulators, runtime PM, and OF match data. `qcom_snps_hsphy_read_override_param_seq()` reads only the override properties described by the matched table.
- Runtime behavior: `qcom_snps_hsphy_init()` enables rails/clocks, toggles reset, sets UTMI/common overrides, applies any stored analog overrides, and exits POR/suspend states. Runtime suspend enables auto-resume only for host mode.
- Risks/study notes: `qcom_snps_hsphy_override_param_update_val()` does not validate “no exact match” cleanly; if a DT value is not present in the mapping table, the loop falls through to the last table entry. The clock init path also notes incomplete DT clock modeling and manually fetches clocks instead of using full bulk lookup.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-uniphy-pcie-28lp.c`
- Purpose: Qualcomm UNIPHY PCIe PHY driver for 28LP-style blocks on IPQ5018/IPQ5332, with fixed-rate pipe clock export and per-lane initialization sequences.
- Important symbols/config: `struct qcom_uniphy_pcie_data` describes lane spacing, PHY generation, init register list, and exported pipe-clock rate. `ipq5018_regs[]` and `ipq5332_regs[]` are the visible programming sequences.
- Dependencies/integration: generic PHY, bulk clocks, reset-control array, OF match data, and clock-provider support. `phy_pipe_clk_register()` exposes the pipe clock to downstream clock consumers.
- Runtime behavior: `power_on()` asserts/deasserts resets with fixed delays, enables all clocks, waits again, and writes the init sequence once per lane. `power_off()` simply disables clocks and reasserts reset.
- Risks/study notes: there is no readiness polling after initialization, so success means “sequence issued” rather than “link-capable”. The helper macro `phy_to_dw_phy()` refers to `struct qca_uni_pcie_phy`, which is not defined in this file; it is unused, but it is stale/broken if someone later tries to use it.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-hs-28nm.c`
- Purpose: Qualcomm 28nm USB HS PHY driver with explicit clock/reset/regulator sequencing, optional init table playback, retention control, and DP/DM wake interrupt setup.
- Important symbols/config: `struct hsphy_data` carries an optional `init_seq`; `init_seq_femtophy[]` is the only visible sequence. `hsphy_priv` stores the two reset lines (`phy`, `por`), three clocks, three regulators, and current PHY mode.
- Dependencies/integration: generic PHY plus OF match data. Separate `.init/.exit` and `.power_on/.power_off` split clock/reset sequencing from regulator/retention handling.
- Runtime behavior: `.init` enables clocks, toggles `phy_reset`, replays the optional init table, then does a POR reset that also clears retention. `.power_on/.power_off` only manage rails and high-voltage interrupt/retention behavior.
- Risks/study notes: there is no runtime PM support here, so low-power transitions depend on explicit PHY calls. Regulator loads are set in probe but never dropped back to zero on remove/power-off. High-voltage wake interrupt behavior is entirely mode-derived and assumes the mode has been kept current by the caller.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-hs.c`
- Purpose: Qualcomm ULPI-based USB HS PHY driver that programs vendor ULPI registers, controls rails/clocks/resets, and optionally tracks VBUS via extcon.
- Important symbols/config: `struct ulpi_seq` models a DT-provided init script (`qcom,init-seq`). `qcom_usb_hs_phy_set_mode()` either configures ULPI interrupt generation or drives `ULPI_MISC_A_VBUSVLDEXTSEL` depending on whether an extcon-backed VBUS notifier is present.
- Dependencies/integration: built as a ULPI driver, not a platform driver. Uses generic PHY, ULPI core, two clocks, two regulators, optional POR reset, and optional extcon.
- Runtime behavior: `power_on()` enables clocks/rails, writes the ULPI init sequence, optionally resets the PHY, then registers an extcon notifier if VBUS is externally supplied. `power_off()` unregisters the notifier and turns supplies/clocks off.
- Risks/study notes: power-off/error unwinds disable rails and clocks but do not restore regulator load or voltage settings. The init sequence is opaque vendor data from DT, so correctness depends heavily on board firmware/device-tree content.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-hsic.c`
- Purpose: minimal Qualcomm ULPI HSIC PHY driver that enables calibration clocks, programs HSIC mode/calibration registers, and switches pinmux state.
- Important symbols/config: writes `ULPI_HSIC_IO_CAL` and `ULPI_HSIC_CFG`, then sets `ULPI_IFC_CTRL_AUTORESUME` off. `struct qcom_usb_hsic_phy` stores three clocks plus the pinctrl handle.
- Dependencies/integration: ULPI driver, generic PHY, pinctrl, and named clocks `phy`, `cal`, `cal_sleep`.
- Runtime behavior: `power_on()` enables all clocks, sets a fixed periodic calibration interval, enables HSIC calibration, switches pins to `PINCTRL_STATE_DEFAULT`, enables HSIC mode, and disables ULPI autoresume. `power_off()` only disables clocks.
- Risks/study notes: there is no reverse pinctrl transition on power-off and no reset/regulator handling. The code assumes the default pin state is the active HSIC state and never validates alternate low-power states.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-ss.c`
- Purpose: simple Qualcomm SuperSpeed USB PHY driver for 28nm-era hardware using a small MMIO register set, optional split resets, bulk clocks, and bulk regulators.
- Important symbols/config: `qcom_ssphy_do_reset()` supports two hardware models: direct `PHY_RESET` bit toggling when no reset controllers exist, or separate `com` and `phy` reset lines. `PHY_CTRL0/2/4` bits drive PCS clock selection, lane power, ref enable, and test power-down.
- Dependencies/integration: generic PHY, 3 clocks (`ref`, `ahb`, `pipe`), 2 regulators, and optional reset controls.
- Runtime behavior: `power_on()` enables rails/clocks, resets the block, selects PCS clock, powers lane 0, enables ref PHY, and exits test power-down. `power_off()` reverses those register bits then disables clocks/regulators.
- Risks/study notes: there is no status polling or lock/ready verification, so bring-up is optimistic. The driver does not expose or use `mode` after probe, suggesting the stored `enum phy_mode` is leftover scaffolding.

## `sources/bpf-next/drivers/phy/ralink/Kconfig`
- Purpose: Kconfig entries for Ralink/MediaTek PHY drivers in this directory.
- Important symbols/config: `PHY_MT7621_PCI` enables the MT7621 PCIe PHY and selects `GENERIC_PHY` plus `REGMAP_MMIO`; `PHY_RALINK_USB` enables the Ralink USB PHY and selects `GENERIC_PHY` plus `MFD_SYSCON`.
- Dependencies/integration: both support `COMPILE_TEST`; the PCI PHY also requires `OF` when built for Ralink.
- Risks/study notes: build wiring is straightforward; the help text indicates broad SoC reuse, but the actual driver set is still platform-specific.

## `sources/bpf-next/drivers/phy/ralink/Makefile`
- Purpose: object build mapping for the Ralink PHY directory.
- Important symbols/config: `phy-mt7621-pci.o` is built under `CONFIG_PHY_MT7621_PCI`; `phy-ralink-usb.o` under `CONFIG_PHY_RALINK_USB`.
- Dependencies/integration: directly mirrors the Kconfig symbols; no composite objects or conditional subparts.
- Risks/study notes: none in the file itself; it is a simple build manifest.

## `sources/bpf-next/drivers/phy/ralink/phy-mt7621-pci.c`
- Purpose: MediaTek MT7621 PCIe PHY driver that configures SSC/PLL parameters using a regmap over MMIO, with optional pipe-reset bypass for revision E2.
- Important symbols/config: `mt7621_set_phy_for_ssc()` is the main analog tuning routine and branches on XTAL rate. `mt7621_bypass_pipe_rst()` applies a SoC revision quirk. `mt7621_phy_rmw()` deliberately avoids `regmap_write_bits()` because the author found masked writes unreliable for this hardware.
- Dependencies/integration: generic PHY, regmap MMIO, system clock, DT PHY xlate with `<dt-bindings/phy/phy.h>`, and `soc_device_match()` for the E2 quirk.
- Runtime behavior: `.init` optionally bypasses pipe reset then programs SSC-related PLL fields; `.power_on/.power_off` just enable or disable the PHY via force-mode bits, optionally mirroring to the second port offset.
- Risks/study notes: the driver exposes only one `struct phy` and uses `of_xlate` to mutate `has_dual_port` based on the caller’s phandle argument, so port selection is stateful rather than per-instance. That is compact, but it means the shared PHY object carries request-specific state.

## `sources/bpf-next/drivers/phy/ralink/phy-ralink-usb.c`
- Purpose: Ralink/MediaTek USB2 PHY driver that gates clocks via syscon, switches USB0 into host mode, toggles device/host reset lines, and optionally programs extra MT7628 analog registers.
- Important symbols/config: match data encodes the clock-enable bitmask for each compatible. `ralink_usb_phy_init()` is only used when a dedicated MMIO resource exists and writes a fixed analog sequence into U2 PHY registers.
- Dependencies/integration: generic PHY, syscon regmap, two reset lines (`host`, `device`), and optional platform MMIO resource for MT7628-class hardware.
- Runtime behavior: `power_on()` enables PHY clocks in `CLKCFG1`, forces host mode in `SYSCFG1`, deasserts resets, waits 10 ms, optionally initializes extra PHY registers, then logs USB wake/UTMI width status. `power_off()` disables the clock bits and reasserts resets.
- Risks/study notes: behavior is strongly SoC-specific and mostly hard-coded. There is no locking around syscon updates, and `power_on()` logs status on every invocation rather than once at probe.

## `sources/bpf-next/drivers/phy/realtek/Kconfig`
- Purpose: Kconfig entries for Realtek RTD USB2/USB3 PHY drivers.
- Important symbols/config: `PHY_RTK_RTD_USB2PHY` and `PHY_RTK_RTD_USB3PHY` both depend on `USB_SUPPORT` and select `GENERIC_PHY`, `USB_PHY`, and `USB_COMMON`.
- Dependencies/integration: guarded by `ARCH_REALTEK || COMPILE_TEST`.
- Risks/study notes: the config side is simple; both drivers are clearly positioned as PHY companions for Synopsys DWC3-based Realtek SoCs.

## `sources/bpf-next/drivers/phy/realtek/Makefile`
- Purpose: build manifest for the Realtek PHY directory.
- Important symbols/config: `phy-rtk-usb2.o` and `phy-rtk-usb3.o` map directly to the two Kconfig symbols.
- Dependencies/integration: no special linkage or sub-objects.
- Risks/study notes: none in the file itself.

## `sources/bpf-next/drivers/phy/realtek/phy-rtk-usb2.c`
- Purpose: Realtek RTD USB2 PHY driver with multi-page vendor register access, DT/default parameter tables, efuse-based compensation, connect/disconnect toggling, and debugfs state dumps.
- Important symbols/config: `struct phy_cfg` defines default page0/page1/page2 parameter images plus policy flags such as `check_efuse`, `do_toggle`, `usb_dc_disconnect_at_page0`, and `is_double_sensitivity_mode`. `struct phy_parameter` carries per-port efuse results and DT tuning adjustments. `rtk_phy_read()/write()` implement the vendor UTMI sideband protocol through `GUSB2PHYACC0`.
- Dependencies/integration: generic PHY with `.connect/.disconnect`, platform MMIO, NVMEM cells (`usb-dc-cal`, `usb-dc-dis`), optional debugfs, and SoC-specific match data copied at probe time.
- Runtime behavior: probe copies the matched `phy_cfg`, maps sideband registers per PHY port, reads DT overrides and efuses, folds them into cached page tables, then `rtk_phy_init()` writes all configured pages and performs a toggle/recalibration sequence. Connect/disconnect call back into `do_rtk_phy_toggle()` to adjust sensitivity/driving and retrigger auto calibration.
- Risks/study notes: `parse_phy_data()` uses `of_iomap()` directly with no error checks or explicit unmap path, and adds `+ index` to the second mapping, so the register layout assumption is very specific. The driver mutates the copied `phy_cfg` and cached page arrays at runtime, which keeps stateful calibration data in a shared mutable structure. Debugfs exposes current cached-vs-readback state, which is valuable for board bring-up.

## `sources/bpf-next/drivers/phy/realtek/phy-rtk-usb3.c`
- Purpose: Realtek RTD USB3 PHY driver using MDIO-like sideband accesses, SoC-specific parameter tables, optional efuse tuning, and toggle-based recalibration.
- Important symbols/config: `struct phy_cfg` holds a flat register/value table plus policy flags `do_toggle`, `do_toggle_once`, `use_default_parameter`, and `check_rx_front_end_offset`. `rtk_phy_read()/write()` talk through a single MDIO control register. `update_amplitude_control_value()` merges DT/efuse values into registers `0x20`/`0x21`.
- Dependencies/integration: generic PHY, platform MMIO, optional NVMEM cell `usb_u3_tx_lfps_swing_trim`, optional debugfs, and per-SoC config via OF match data.
- Runtime behavior: probe copies the matched config, maps the MDIO control register, reads amplitude/efuse tuning, updates the cached parameter table, and registers one PHY. `rtk_phy_init()` writes the table, performs calibration toggle(s), and for some SoCs can re-enter the toggle path after inspecting RX offset debug registers.
- Risks/study notes: `do_toggle_once` mutates the shared config’s `do_toggle` flag, so initialization changes driver state globally for later calls. Connect and disconnect both invoke the same toggle routine; the `connect` boolean is effectively unused in the visible code. As in the USB2 driver, `of_iomap()` usage is unchecked and unmanaged.

## `sources/bpf-next/drivers/phy/renesas/Kconfig`
- Purpose: Kconfig menu for Renesas PHY drivers.
- Important symbols/config: visible entries cover Gen2 USB PHY, Gen3 PCIe/USB2/USB3 PHYs, RZ/G3E USB3, and an Ethernet SerDes driver. Dependencies are mostly `ARCH_RENESAS`, with some `COMPILE_TEST`, `USB_SUPPORT`, `REGULATOR`, and `EXTCON` constraints.
- Dependencies/integration: several options select `GENERIC_PHY`; USB2 Gen3 also selects `MULTIPLEXER` and `USB_COMMON`.
- Risks/study notes: the file explicitly asks for alphabetical ordering, which matters for maintenance consistency.

## `sources/bpf-next/drivers/phy/renesas/Makefile`
- Purpose: build manifest for Renesas PHY drivers.
- Important symbols/config: each Kconfig symbol maps directly to one object file, including `phy-rcar-gen2.o` and `phy-rcar-gen3-pcie.o` from this subset.
- Dependencies/integration: flat mapping only.
- Risks/study notes: none in the file itself.

## `sources/bpf-next/drivers/phy/renesas/phy-rcar-gen2.c`
- Purpose: Renesas R-Car Gen2 USB PHY driver that multiplexes shared PHY channels between two consumers per channel and powers USBHS variants when selected.
- Important symbols/config: `struct rcar_gen2_channel` owns two `struct rcar_gen2_phy` objects and a `selected_phy` owner marker. Match data provides per-channel `select_value` tables and chooses between `rcar_gen2_phy_ops` and `rz_g1c_phy_ops`.
- Dependencies/integration: generic PHY, platform MMIO, one shared `usbhs` clock, device-tree child nodes for channels, and OF PHY xlate that maps a child-node phandle plus argument index to one of two PHY instances.
- Runtime behavior: `rcar_gen2_phy_init()` uses `cmpxchg()` on `selected_phy` to enforce one active consumer per channel, enables the clock, and updates `UGCTRL2` mux bits. `power_on()/power_off()` only do extra PLL/SUSPM sequencing when the selected path is USBHS rather than PCI/USB3.
- Risks/study notes: `clk_prepare_enable(drv->clk)` in `rcar_gen2_phy_init()` ignores its return value. The exclusive-access model is notable: two PHY handles exist per channel, but only one may be initialized at a time. Power sequencing differs between generic Gen2 and RZ/G1C match data, so the select table and ops pairing matters.

## `sources/bpf-next/drivers/phy/renesas/phy-rcar-gen3-pcie.c`
- Purpose: minimal Renesas R-Car Gen3 PCIe PHY driver for R8A77980-style hardware with a single power-down control bit.
- Important symbols/config: `PHY_CTRL` and `PHY_CTRL_PHY_PWDN` are the only visible hardware controls. `rcar_gen3_phy_pcie_modify_reg()` wraps read-modify-write under a spinlock.
- Dependencies/integration: generic PHY, platform MMIO, runtime PM enablement, and one compatible in the match table.
- Runtime behavior: `.power_on` clears `PHY_PWDN`; `.power_off` sets it. Probe enables runtime PM, creates one PHY, and registers a simple OF provider.
- Risks/study notes: the driver has no clock/reset/regulator handling and no status polling, so it assumes the surrounding PCIe controller or power domain infrastructure handles everything else. Runtime PM is enabled manually in probe/remove, but there are no device PM callbacks in this file.
