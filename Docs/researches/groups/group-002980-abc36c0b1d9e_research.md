## `sources/bpf-next/drivers/phy/phy-common-props-test.c`
- Purpose: KUnit coverage for the PHY common-property lookup API, specifically `rx-polarity` / `tx-polarity` parsing, name matching, default fallback, and unsupported-value rejection.
- Important symbols: each test builds a software `fwnode_handle` with `PROPERTY_ENTRY_*`; the main APIs under test are `phy_get_manual_rx_polarity()`, `phy_get_manual_tx_polarity()`, and one direct `phy_get_rx_polarity()` call to exercise `PHY_POL_AUTO`.
- Dependencies/integration: depends on KUnit, firmware node/property helpers, and `dt-bindings/phy/phy.h` enum values. It encodes the intended contract for the implementation in `phy-common-props.c`.
- Risks/study notes: coverage is focused on count mismatches, missing names, `"default"` fallback, and unsupported `AUTO`; it does not cover `NULL` lookup keys, `NULL` fwnodes, allocation/read failures, or TX generic API paths beyond the manual wrapper.

## `sources/bpf-next/drivers/phy/phy-common-props.c`
- Purpose: shared helpers to read per-mode PHY polarity properties from firmware nodes, with wrappers for RX/TX and “manual only” variants.
- Important symbols: `fwnode_get_u32_prop_for_name()` is the core lookup routine; `phy_get_polarity_for_mode()` adds supported-value filtering; exported ABI is `phy_get_rx_polarity()`, `phy_get_tx_polarity()`, `phy_get_manual_rx_polarity()`, and `phy_get_manual_tx_polarity()`.
- Dependencies/integration: uses generic fwnode/property APIs, dynamic allocation for array reads, kernel logging, and exports GPL symbols for other PHY drivers.
- Risks/study notes: `n_props <= 0` is treated as “missing property” and silently falls back to the default, so negative count errors are not distinguished from absence. The helper also treats the single-value case specially, effectively ignoring `names_title` lookup if only one numeric entry exists.

## `sources/bpf-next/drivers/phy/phy-core-mipi-dphy.c`
- Purpose: computes default MIPI D-PHY timing parameters and validates caller-provided timing structures against the spec-derived limits.
- Important symbols: `phy_mipi_dphy_calc_config()` fills `struct phy_configure_opts_mipi_dphy`; exported helpers are `phy_mipi_dphy_get_default_config()`, `phy_mipi_dphy_get_default_config_for_hsclk()`, and `phy_mipi_dphy_config_validate()`.
- Dependencies/integration: relies on `linux/phy/phy-mipi-dphy.h`, time constants like `PSEC_PER_SEC`, and is a library-style helper used by PHY drivers rather than a device driver itself.
- Risks/study notes: both config generation and validation derive `ui` from `hs_clk_rate`; the visible code does not guard against `lanes == 0` in the derived-clock path or `cfg->hs_clk_rate == 0` in validation, so misuse could reach invalid division paths. The chosen `hs_trail` default assumes reverse-direction HS mode support.

## `sources/bpf-next/drivers/phy/phy-core.c`
- Purpose: the generic PHY framework core: provider registration, DT/non-DT lookup, object lifetime, runtime PM wrappers, and standard consumer operations like `phy_init()`, `phy_power_on()`, and `phy_configure()`.
- Important symbols: global framework state includes `phy_class`, `phy_provider_list`, `phys`, and `phy_ida`; major API surfaces are `phy_get()/phy_put()`, `of_phy_get()/of_phy_put()`, `phy_create()/phy_destroy()`, provider registration helpers, and operation wrappers such as `phy_validate()`.
- Dependencies/integration: tightly coupled to the device model, devres, OF phandles, runtime PM, regulators, debugfs, and module refcounting. This is the integration point every generic-PHY provider/consumer in this subset depends on.
- Risks/study notes: sequencing is largely caller-enforced. `phy_exit()` and `phy_power_off()` unconditionally decrement `init_count` / `power_count`, so misuse can underflow counts. `_of_phy_get()` collapses phandle parsing failure into `-ENODEV`, and several wrappers intentionally return `0` on `NULL` PHYs to support optional resources.

## `sources/bpf-next/drivers/phy/phy-google-usb.c`
- Purpose: Google USB2 PHY provider with Type-C orientation awareness; it toggles PHY VBUS-valid signaling and performs a fixed register/clock/reset bring-up sequence.
- Important symbols: `struct google_usb_phy` and `struct google_usb_phy_instance`; register fields under `USBCS_USB2PHY_CFG*` and `USBCS_PHY_CFG1_*`; callbacks `google_usb2_phy_init()`, `google_usb2_phy_exit()`, `google_usb_set_orientation()`, and DT xlate `google_usb_phy_xlate()`.
- Dependencies/integration: depends on syscon/regmap lookup by phandle args, a named MMIO resource `usbdp_top`, bulk clocks/resets, runtime PM state checks, the generic PHY framework, and the Type-C switch API.
- Risks/study notes: only one PHY instance (`GOOGLE_USB2_PHY`) is implemented. `regmap_read()` return codes are ignored in the visible paths, and orientation changes only update registers when the parent device is runtime-active, so correctness depends on surrounding PM policy.

## `sources/bpf-next/drivers/phy/phy-lgm-usb.c`
- Purpose: Intel LGM USB PHY driver using the legacy `usb_phy` subsystem, with extcon-driven cable/orientation state reflected into TCPC-style control registers and VBUS regulator state.
- Important symbols: `struct tca_apb`, reset name tables `PHY_RESETS` / `CTL_RESETS`, `phy_init()`, `phy_shutdown()`, `phy_set_vbus()`, worker `tca_work()`, and notifier hooks.
- Dependencies/integration: uses reset controls, a `vbus` regulator, workqueues, extcon state/properties via `usb_phy`, and `usb_add_phy_dev()` rather than the generic PHY provider API.
- Risks/study notes: several reset-control calls ignore return values. Runtime connection state is asynchronous through extcon/workqueue, and the driver has very little defensive handling beyond logging if polarity or VBUS updates fail.

## `sources/bpf-next/drivers/phy/phy-lpc18xx-usb-otg.c`
- Purpose: minimal NXP LPC18xx/43xx USB OTG PHY provider that gates a 480 MHz clock and flips a single syscon bit to enable/disable the internal PHY.
- Important symbols: `struct lpc18xx_usb_otg_phy`, `LPC18XX_CREG_CREG0_USB0PHY`, and the four `phy_ops` methods for init/exit/power_on/power_off.
- Dependencies/integration: depends on a parent-node syscon regmap, one clock, and the generic PHY provider registration via `of_phy_simple_xlate`.
- Risks/study notes: there is no status polling or reset sequencing beyond clock and syscon writes; operation assumes the clock can be driven exactly to 480 MHz and that clearing the syscon bit is sufficient for enable.

## `sources/bpf-next/drivers/phy/phy-nxp-ptn3222.c`
- Purpose: very small generic-PHY wrapper for the PTN3222 eUSB2 redriver, exposing only supply enable/disable and reset GPIO deassert/assert through `init`/`exit`.
- Important symbols: `struct ptn3222`, `NUM_SUPPLIES`, constant supply descriptors `ptn3222_supplies`, and `ptn3222_init()` / `ptn3222_exit()`.
- Dependencies/integration: bound as an I2C driver, but the visible code does not program any I2C registers; it uses optional reset GPIO, bulk regulators with fixed load metadata, and registers as a simple PHY provider.
- Risks/study notes: the `i2c_client` is stored but unused in the visible implementation, so the driver is presently a power/reset shell. Probe logging on `devm_phy_create()` failure uses stale `ret` instead of `PTR_ERR(ptn3222->phy)`.

## `sources/bpf-next/drivers/phy/phy-pistachio-usb.c`
- Purpose: IMG Pistachio USB2 PHY provider that selects a reference-clock source/rate, programs FSEL straps, and polls for PHY/UTMI clocks plus VBUS fault status during power-on.
- Important symbols: `fsel_rate_map[]`, `USB_PHY_CONTROL1_*`, `USB_PHY_STRAP_CONTROL_*`, `USB_PHY_STATUS_*`, and `pistachio_usb_phy_power_on()`.
- Dependencies/integration: uses a syscon regmap from `img,cr-top`, one `usb_phy` clock, DT property `img,refclk`, and generic PHY provider registration.
- Risks/study notes: only power-on/off are implemented, with no separate init stage. The driver is strict about allowed clock-rate/FSEL combinations and fails fast on unsupported rates or a `VBUS_FAULT` status bit.

## `sources/bpf-next/drivers/phy/phy-snps-eusb2.c`
- Purpose: SoC-specific Synopsys eUSB2 HS PHY driver shared between Qualcomm SM8550 and Samsung Exynos2200, with optional chaining to a repeater PHY.
- Important symbols: `struct snps_eusb2_hsphy`, per-SoC `snps_eusb2_phy_drvdata`, ref-clock tables, register-write helper `snps_eusb2_hsphy_write_mask()`, SoC init routines `exynos_snps_eusb2_hsphy_init()` / `qcom_snps_eusb2_hsphy_init()`, and the top-level `snps_eusb2_hsphy_init()/exit()/set_mode()`.
- Dependencies/integration: depends on bulk clocks, regulators, optional reset control, generic PHY core, DT match data, and an optional nested PHY obtained through `devm_of_phy_optional_get()` for repeater coordination.
- Risks/study notes: bring-up is almost entirely fixed register programming with minimal hardware-status verification. Probe requires one clock named `"ref"`; missing that name is fatal. Mode changes are forwarded to the repeater, so the combined topology matters.

## `sources/bpf-next/drivers/phy/phy-xgene.c`
- Purpose: large AppliedMicro X-Gene multipurpose PHY driver implementing indirect CMU/SerDes register access and extensive SATA tuning/calibration logic; the file explicitly says only Gen3 SATA with external clock is currently supported.
- Important symbols: `struct xgene_phy_ctx`, `struct xgene_sata_override_param`, indirect access helpers `sds_wr()/sds_rd()`, CMU/SerDes helpers, `xgene_phy_hw_init_sata()`, and calibration flow such as `xgene_phy_gen_avg_val()`.
- Dependencies/integration: uses MMIO to an SDS block, optional clock, DT override arrays (`apm,*` properties), module parameter `preA3Chip`, and generic PHY xlate where `args[0]` selects a mode enum.
- Risks/study notes: the xlate path accepts multiple mode IDs, but initialization only supports `MODE_SATA`; other modes fail later. The code contains many hard-coded magic values and several calibration failures only log and continue, so partial bring-up is possible.

## `sources/bpf-next/drivers/phy/qualcomm/Kconfig`
- Purpose: build-time configuration surface for Qualcomm/Atheros PHY drivers in this subtree.
- Important symbols/configuration: entries include standalone drivers like `PHY_QCOM_EDP`, `PHY_QCOM_QUSB2`, `PHY_QCOM_EUSB2_REPEATER`, `PHY_QCOM_M31_EUSB`, and the `menuconfig PHY_QCOM_QMP` subtree with per-protocol variants. Most entries `select GENERIC_PHY`; some also select `MFD_SYSCON`, `DRM_AUX_BRIDGE`, or `RESET_CONTROLLER`.
- Dependencies/integration: encodes arch/build constraints (`ARCH_QCOM`, `OF`, `COMMON_CLK`, `EXTCON`, `PCI`, `USB`, `NVMEM`) and therefore controls which source files in `qualcomm/Makefile` can participate in a kernel build.
- Risks/study notes: a few options are `bool` rather than `tristate` (`PHY_QCOM_UNIPHY_PCIE_28LP`), and several comments note build restrictions when `EXTCON=m`. The QMP submenu defaults subordinate drivers to `PHY_QCOM_QMP`.

## `sources/bpf-next/drivers/phy/qualcomm/Makefile`
- Purpose: object mapping for the Qualcomm/Atheros PHY subtree.
- Important symbols/configuration: each `obj-$(CONFIG_...)` line binds one Kconfig symbol to one or more objects; `PHY_QCOM_QMP_COMBO` is notable for building both `phy-qcom-qmp-combo.o` and `phy-qcom-qmp-usbc.o`.
- Dependencies/integration: this is the direct link layer between `qualcomm/Kconfig` selections and compiled driver objects.
- Risks/study notes: no local aggregation logic beyond Kbuild mapping. New or missing Kconfig symbols here immediately affect object inclusion; the file shows `phy-qcom-eusb2-repeater.o` is integrated as a first-class build target.

## `sources/bpf-next/drivers/phy/qualcomm/phy-ath79-usb.c`
- Purpose: Atheros AR71xx/9xxx USB PHY provider implemented purely as reset-line choreography.
- Important symbols: `struct ath79_usb_phy`, mandatory `reset`, optional `no_suspend_override`, and the `power_on`/`power_off` ops. The comment explains the suspend-override signal is inverted.
- Dependencies/integration: uses reset controller handles, generic PHY creation, and simple OF xlate for `qca,ar7100-usb-phy`.
- Risks/study notes: correctness depends on reset ordering and the inverted optional line semantics. Error recovery explicitly undoes partially applied reset changes.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-apq8064-sata.c`
- Purpose: Qualcomm APQ8064 SATA PHY driver that writes a fixed PLL/PHY initialization sequence, then polls for PLL lock and TX/RX calibration completion.
- Important symbols: `struct qcom_apq8064_sata_phy`, the register block definitions for `UNIPHY_PLL_*` and `SATA_PHY_*`, helper `poll_timeout()`, and `qcom_apq8064_sata_phy_init()/exit()`.
- Dependencies/integration: uses MMIO, a `"cfg"` clock enabled at probe time, the generic PHY framework, and OF matching.
- Risks/study notes: the file is heavily magic-value driven and offers no parameterization. The timeout comment says “1 sec” but `TIMEOUT_MS` is `10000`, i.e. 10 seconds, so the code/comment pair is inconsistent.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-edp.c`
- Purpose: Qualcomm DP/eDP PHY driver with versioned PLL programming backends (v4/v6/v8), link training voltage/pre-emphasis handling, and exported PHY-derived clocks.
- Important symbols: `struct qcom_edp`, `struct qcom_edp_phy_cfg`, `struct phy_ver_ops`, swing/pre-emphasis tables, `qcom_edp_phy_init()/configure()/power_on()/set_mode()`, and the two clock providers `dp_link_hw` / `dp_pixel_hw`.
- Dependencies/integration: uses four MMIO regions (`edp`, `tx0`, `tx1`, `pll`), bulk clocks, two regulators, DP configure options (`struct phy_configure_opts_dp`), internal QSERDES register headers, generic PHY provider registration, and `devm_of_clk_add_hw_provider()` to feed display clock consumers.
- Risks/study notes: only link rates 1620/2700/5400/8100 are handled. The init path enables supplies/clocks before version callbacks like `com_clk_fwd_cfg()` and `com_bias_en_clkbuflr()`, but visible early returns there do not unwind already-enabled resources. Power-on behavior also assumes `dp_opts` was configured first.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-eusb2-repeater.c`
- Purpose: Qualcomm PMIC eUSB2 repeater driver that enables regulators, applies PMIC-specific and DT-provided tuning values, and exposes host/device mode workarounds through generic PHY mode-setting.
- Important symbols: `struct eusb2_repeater`, per-compatible `eusb2_repeater_cfg` tables, `eusb2_repeater_init()`, `eusb2_repeater_set_mode()`, and tuning registers like `EUSB2_TUNE_USB2_PREEM`, `EUSB2_TUNE_IUSB2`, and `EUSB2_TUNE_SQUELCH_U`.
- Dependencies/integration: depends on the parent MFD regmap, bulk regulators named per-compatible config, OF properties for board-level tuning, and generic PHY provider registration. It is intended to pair with upstream HS PHY drivers such as `phy-snps-eusb2.c`.
- Risks/study notes: on init timeout/error the visible code does not disable regulators or clear repeater enable. DT squelch tuning only applies if the provided value exactly matches one of the hard-coded `squelch_detector[]` entries.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-ipq4019-usb.c`
- Purpose: IPQ4019 USB PHY provider with two compatible-selected implementations: HS and SS, both modeled as reset sequences.
- Important symbols: `struct ipq4019_usb_phy`, reset lines `por_rst` and optional `srif_rst`, and separate `phy_ops` tables `ipq4019_usb_hs_phy_ops` / `ipq4019_usb_ss_phy_ops`.
- Dependencies/integration: uses reset controls, one MMIO resource, generic PHY creation from OF match data, and simple provider registration.
- Risks/study notes: the mapped MMIO base is not used anywhere in the visible file. Behavior is entirely sleep-based reset timing without hardware status reads, so it assumes reset lines are sufficient bring-up control.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-ipq806x-sata.c`
- Purpose: Qualcomm IPQ806x SATA PHY driver that programs a small set of tuning fields for SSC, TX pre-emphasis/amplitude, RX EQ, and PHY reset release.
- Important symbols: `struct qcom_ipq806x_sata_phy`, `SATA_PHY_P0_PARAM*` registers/macros, and `qcom_ipq806x_sata_phy_init()/exit()`.
- Dependencies/integration: uses MMIO, a probe-time enabled `"cfg"` clock, generic PHY creation, and OF matching.
- Risks/study notes: the sequence is simple and mostly unchecked; there are no calibration or lock-status polls. Tuning values are fixed in code, so board/SoC variance is not exposed here.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-ipq806x-usb.c`
- Purpose: Qualcomm IPQ806x USB PHY driver covering both HS and SS blocks, with SS support including CR-bus reads/writes to internal SSPHY registers for equalization and deemphasis tuning.
- Important symbols: local `struct usb_phy`, helpers `usb_phy_write_readback()`, `usb_ss_write_phycreg()`, `usb_ss_read_phycreg()`, HS/SS init-exit paths, and `struct phy_drvdata` used as OF match data to select ops and required ref-clock rate.
- Dependencies/integration: uses platform MMIO, `"ref"` and optional `"xo"` clocks, device properties `qcom,rx-eq`, `qcom,tx-deamp_3_5db`, `qcom,mpll`, and the generic PHY provider API.
- Risks/study notes: `clk_set_rate()` on the ref clock is not checked. The SS exit path comment says TEST_POWERDOWN should be set for retention, but the visible write passes `0x0`, so comment and code disagree. The driver also uses raw `devm_ioremap()` after `platform_get_resource()` rather than `devm_ioremap_resource()`.
