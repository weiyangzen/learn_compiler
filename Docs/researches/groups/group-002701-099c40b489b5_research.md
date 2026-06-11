## `sources/bpf-next/drivers/net/phy/phylink.c`
- Purpose: core phylink orchestration layer between MAC, optional PCS, optional PHY, and optional SFP hot-plug bus. It owns link validation, mode selection, state transitions, ethtool plumbing, WoL/EEE handling, and fixed-link/in-band emulation.
- Important symbols: `struct phylink` is the central state container; `phylink_create()/destroy()/start()/stop()` define lifecycle; `phylink_validate*()` constrains supported/advertised modes; `phylink_major_config()` is the main MAC/PCS reconfiguration path; `phylink_resolve()` is the async state machine worker; `phylink_pcs_neg_mode()` selects PCS negotiation mode; `phylink_ethtool_*()` and `phylink_mii_ioctl()` expose user interfaces.
- Configuration/model details: three main AN modes are tracked separately as configured/requested/active (`cfg_link_an_mode`, `req_link_an_mode`, `act_link_an_mode`); disable bits (`PHYLINK_DISABLE_*`) gate resolver behavior; PCS state has explicit startup states; capability conversion is driven by `phylink_caps_params[]`, interface max-speed helpers, and rate-matching logic.
- Dependencies: heavily coupled to phylib (`struct phy_device`, `phy_*`), PCS ops (`struct phylink_pcs_ops`), MAC ops (`struct phylink_mac_ops`), ethtool linkmode helpers, GPIO/timer/workqueue infrastructure, SFP core (`sfp_bus_*`), and firmware-node parsing (`fixed-link`, `managed = "in-band-status"`).
- Integration role: MAC drivers call into this file for lifecycle, PHY attach/detach, link change notifications, ethtool/WoL/EEE operations, and MII emulation. PCS drivers plug in via callbacks. SFP modules feed interface/media changes back through `sfp_upstream_ops`.
- Risks: concurrency is subtle (`state_mutex`, `phydev_mutex`, PHY lock ordering); behavior differs materially across fixed, PHY, and in-band modes; incorrect PCS capability reporting can force invalid mode choices; SFP interface reselection can trigger disruptive major reconfig; many paths intentionally emulate link state/MII data, so consumers must not assume a real PHY exists.
- Study notes: focus on the resolver loop and `phylink_major_config()` first; then trace creation/validation, PHY bring-up, and SFP-specific reconfiguration. The helper exports near the bottom (`phylink_decode_*`, `phylink_mii_c22_*`) are reusable PCS-driver building blocks.

## `sources/bpf-next/drivers/net/phy/qcom/Kconfig`
- Purpose: build-time configuration for Qualcomm PHY drivers.
- Important symbols: `QCOM_NET_PHYLIB` is a shared library switch; `AT803X_PHY`, `QCA83XX_PHY`, `QCA808X_PHY`, `QCA807X_PHY` select individual drivers.
- Configuration details: `AT803X_PHY` depends on `REGULATOR`; `QCA807X_PHY` depends on `OF_MDIO` and selects `PHY_PACKAGE`; all leaf drivers select `QCOM_NET_PHYLIB`.
- Dependencies/integration: ties each driver object to Kconfig and ensures common helper code is built whenever a Qualcomm PHY driver is enabled.
- Risks: `QCOM_NET_PHYLIB` has no prompt and is effectively internal; missing dependency symbols will silently hide drivers from configs.
- Study notes: this file explains why the common library exists as a separate object and why QCA807x is the only one that hard-requires PHY package support.

## `sources/bpf-next/drivers/net/phy/qcom/Makefile`
- Purpose: maps Qualcomm PHY Kconfig symbols to built objects.
- Important symbols: `qcom-phy-lib.o` is gated by `CONFIG_QCOM_NET_PHYLIB`; each chipset family has its own `.o`.
- Integration role: ensures the helper library links before/alongside family drivers that call exported helper symbols from `qcom-phy-lib.c`.
- Risks: none in logic; the main maintenance concern is keeping this aligned with Kconfig additions/removals.
- Study notes: useful as the module composition view for the Qualcomm PHY subtree.

## `sources/bpf-next/drivers/net/phy/qcom/at803x.c`
- Purpose: main Qualcomm Atheros AR803x-family PHY driver, covering AR8030/31/32/35, AR9331, QCA9561, and IPQ5018 internal PHY variants.
- Important symbols: `struct at803x_priv` stores DT-derived feature flags, SmartEEE tuning, clock-output config, fiber/1000Base-X mode, and regulator handles; `struct at803x_context` snapshots registers across hardware reset; `at803x_config_init()` handles delay/EEE/clock/hibernation/XNP policy; per-variant probes/config hooks (`at8031_probe`, `at8035_probe`, `ipq5018_probe`, etc.) specialize behavior.
- Configuration details: DT properties drive SmartEEE timing, clock output frequency/strength, PLL retention, hibernation disable, DAC short-cable preset, and optional regulators. RGMII delay is set from `phydev->interface`; AR8031/AR8033 can switch between copper and fiber pages.
- Dependencies: leans on shared helpers from `qcom-phy-lib.c`/`qcom.h` for debug-register access, WoL, interrupts, tunables, cable diagnostics, and status parsing; also uses regulators, reset controls, phylink helpers, and `phy_port` attachment for media-side SerDes handling.
- Integration role: registers a multi-entry `phy_driver[]` table with per-chip callbacks for AN, cable test, WoL, page selection, fiber/copper status, attachable MII port behavior, and IPQ5018-specific init/reset logic.
- Risks: many variant-specific magic register writes with little abstraction; fiber/copper page selection is stateful and easy to get wrong; cable-test and reset recovery paths are intentionally disruptive; `ipq5018_cable_test_start()` appears to write `IPQ5018_PHY_PCS_NEAR_ECHO_THRESH_VAL` back to `...CTRL3`, which is worth rechecking against hardware docs.
- Study notes: separate the generic AR803x flow from AR8031 fiber/1000Base-X extensions and IPQ5018 special handling. The `attach_mii_port` paths are especially relevant for phylink/SFP integration.

## `sources/bpf-next/drivers/net/phy/qcom/qca807x.c`
- Purpose: driver for Qualcomm QCA8072/QCA8075 multi-port/package PHYs, including combo copper/fiber operation, package-level PQSGMII/PSGMII/QSGMII setup, LEDs, GPIO repurposing, and shared stats.
- Important symbols: `struct qca807x_shared_priv` stores package-wide mode/drive strength; `struct qca807x_priv` stores DAC tuning and counters; `qca807x_phy_package_probe_once()` and `_config_init_once()` perform package-global configuration; `qca807x_configure_serdes()` toggles combo port between TP and fiber; LED APIs are split into parse/set/get/reset helpers.
- Configuration details: DT supports `qcom,tx-drive-strength-milliwatt`, `qcom,package-mode`, several DAC flags, and optional `gpio-controller`. Combo ports expose fiber capability by setting `phydev->max_n_ports = 2` and FIBRE linkmode bits.
- Dependencies: depends on `PHY_PACKAGE`, `phy_port`, shared Qualcomm helpers (`at803x_*`, `qca808x_*`, `qcom_phy_*`), gpiolib, and phylib package accessors such as `__phy_package_read*`.
- Integration role: one driver instance participates in package-wide programming, per-port status, optional LED offload, optional GPIO controller registration, and media-side SerDes reconfiguration for SFP/combo use.
- Risks: package-once init is critical and failures can invalidate all member PHYs; combo/fiber behavior depends on chip-configuration register semantics; LED hardware-control status helpers use inverted logic (`status` means force disabled), so callers must read carefully; `qca807x_probe()` tests `phy_read(...CHIP_CONFIGURATION)` as a boolean, not a masked mode value.
- Study notes: understand package-global init before per-port callbacks. The combo port path (`attach_mii_port`, `configure_serdes`, fiber read-status logic) is the main nontrivial integration surface.

## `sources/bpf-next/drivers/net/phy/qcom/qca808x.c`
- Purpose: driver for QCA8081, including 2.5G advertisement/status handling, fast retrain tuning, master/slave seed control, cable diagnostics, LED control, link stats, and interface selection between SGMII and 2500Base-X.
- Important symbols: `struct qca808x_priv` tracks LED polarity mode and counters; `qca808x_config_init()` programs most silicon workarounds; `qca808x_read_status()` augments generic C45 status with 2.5G LP advertisement and interface selection; `qca808x_config_aneg()` handles the 2.5G AN register; LED helpers and `qca808x_cable_test_get_status()` are reused by other Qualcomm drivers.
- Configuration details: active-high LED polarity is defaulted unless later overridden; possible host interfaces are derived dynamically based on a “1G only” chip-type bit; fast retrain and master/slave seed logic only apply when 2.5G support is present.
- Dependencies: built atop `at803x_*` helpers plus shared `qcom_phy_*` stats helpers; uses C45 PMA/AN registers and vendor MMD/debug space.
- Integration role: provides the common 2.5G Qualcomm PHY implementation and exports reusable cable-test and LED-register helpers consumed by QCA807x and IPQ5018 paths.
- Risks: many configuration writes ignore intermediate errors after the first checked call; “1G only” detection falls back to true on read failure, suppressing 2.5G interfaces conservatively; master/slave seed logic intentionally mutates behavior on link-down, which can complicate reproducibility.
- Study notes: the most important pieces are `qca808x_config_init()`, `qca808x_read_status()`, and the exported helper functions at the end, because they are shared beyond this driver.

## `sources/bpf-next/drivers/net/phy/qcom/qca83xx.c`
- Purpose: driver for QCA8327/QCA8337 internal switch PHYs, with revision-specific analog tuning, suspend/resume quirks, and basic ethtool statistics.
- Important symbols: `qca83xx_hw_stats[]` defines three counters; `struct qca83xx_priv` accumulates 64-bit software totals; `qca83xx_config_init()` applies revision-dependent magic values; `qca83xx_link_change_notify()` toggles DAC amplitude adjustment for 100M on QCA8327.
- Configuration details: behavior changes by `phydev->dev_flags & QCA8K_DEVFLAGS_REVISION_MASK`; QCA8327 and QCA8337 have different suspend strategies.
- Dependencies: reuses `at803x_debug_reg_*` helpers and generic phylib suspend/reset helpers.
- Integration role: hooks internal switch PHY ports into phylib with chipset-specific initialization and lightweight statistics reporting.
- Risks: revision handling depends on external `dev_flags` correctness; counter accumulation is read-clear style without locking in this file; suspend behavior is highly chip-specific and intentionally avoids full genphy suspend on QCA8327 due to reliability issues.
- Study notes: compact file; most value is in the revision-specific init/suspend logic and in seeing how shared AT803x helper infrastructure extends to switch-integrated PHYs.

## `sources/bpf-next/drivers/net/phy/qcom/qcom-phy-lib.c`
- Purpose: shared Qualcomm PHY helper library for debug-register access, WoL, interrupts, status parsing, MDI/MDIX control, downshift tunables, cable diagnostics, LED register primitives, and counter aggregation.
- Important symbols: `at803x_debug_reg_read/mask/write()` abstract the vendor debug register window; `at803x_set_wol()/at8031_set_wol()/get_wol()` implement common WoL behavior; `at803x_config_intr()/handle_interrupt()` implement standard interrupt flow; `at803x_read_status()` and `at803x_read_specific_status()` are reused by multiple drivers; `qca808x_*` LED/cable/stat helpers are exported for sibling drivers.
- Dependencies: depends on constants/prototypes from `qcom.h`, phylib, ethtool netlink helpers, and MDIO MMD accessors.
- Integration role: this is the glue layer that prevents substantial duplication across `at803x.c`, `qca808x.c`, and `qca807x.c`.
- Risks: helpers often assume common Qualcomm register semantics; several functions intentionally trigger disruptive resets (`at803x_prepare_config_aneg`, downshift change via `phy_init_hw`), so callers must understand side effects.
- Study notes: this file is the best entry point for understanding cross-family commonality. Many exported helpers correspond directly to function pointers in per-chip `phy_driver` tables.

## `sources/bpf-next/drivers/net/phy/qcom/qcom.h`
- Purpose: shared Qualcomm PHY register/bit definitions, small structs, and helper prototypes.
- Important symbols: AT803x status/interrupt/debug register definitions, QCA808x cable-test and LED register encodings, WoL offsets, counter registers, `struct at803x_hw_stat`, `struct at803x_ss_mask`, and `struct qcom_phy_hw_stats`.
- Dependencies/integration: consumed by all Qualcomm PHY source files; function declarations map to exports from `qcom-phy-lib.c`.
- Risks: this header mixes multiple chip families in one namespace; correctness depends on each caller using only the relevant subset.
- Study notes: useful as the canonical map of vendor register space and as a quick guide to which helpers are meant to be cross-file API.

## `sources/bpf-next/drivers/net/phy/qsemi.c`
- Purpose: minimal driver for the legacy Quality Semiconductor QS6612 PHY.
- Important symbols: custom register definitions for mode/interrupt/PCR registers; `qs6612_config_init()` de-isolates the PHY with a hard-coded PCR write; `qs6612_ack_interrupt()` documents non-self-clearing IRQ semantics; `qs6612_config_intr()` and `qs6612_handle_interrupt()` implement interrupt handling.
- Dependencies: straightforward phylib usage only; no shared helper layer.
- Integration role: registers a single `phy_driver` with init and IRQ support for older hardware.
- Risks: initialization relies on a magic constant explicitly called out by the comment as poorly documented; interrupt clearing depends on ordered reads of multiple registers.
- Study notes: small, self-contained example of a classic C22 PHY driver with custom interrupt semantics.

## `sources/bpf-next/drivers/net/phy/qt2025.rs`
- Purpose: Rust phylib driver for the AMCC QT2025 10Gbps SFP+ PHY, including firmware download into internal SRAM for an embedded 8051 controller.
- Important symbols: `kernel::module_phy_driver!` declares the module and firmware dependency; `PhyQT2025::probe()` validates hardware revision, configures PMA/PCS registers, requests firmware, writes 24 KiB into MDIO-accessible SRAM across PCS and PHYXS MMD spaces, then polls boot completion; `read_status()` delegates to generic C45 status.
- Configuration details: hard requirement on firmware file `qt2025-2.0.3.3.fw`; firmware size is capped at 24 KiB (`16K + 8K`); only hardware revision `0xb3xx` is accepted.
- Dependencies: Rust kernel PHY bindings, firmware loader, C45 MDIO register abstractions, and polling utilities.
- Integration role: unlike most drivers here, this is as much a firmware loader/bootstrapper as a status driver.
- Risks: many register writes are vendor magic with partial comments; wrong firmware size or revision rejects probe; no fallback path if boot ROM/SRAM protocol changes.
- Study notes: the split write into PCS then PHYXS at `0x8000+offset` is the key hardware detail. This file is also a good example of idiomatic Rust phylib driver structure.

## `sources/bpf-next/drivers/net/phy/realtek/Kconfig`
- Purpose: Kconfig for Realtek PHY support and optional hwmon exposure.
- Important symbols: `REALTEK_PHY` enables the driver and selects `PHY_PACKAGE`; `REALTEK_PHY_HWMON` adds temperature sensor support.
- Configuration details: `REALTEK_PHY_HWMON` depends on `HWMON` and avoids illegal built-in/module combinations with `!(REALTEK_PHY=y && HWMON=m)`.
- Integration role: separates optional monitoring support into a feature flag while keeping the main driver symbol simple.
- Risks: none in logic; the dependency expression is the main subtlety.
- Study notes: shows that Realtek hwmon support is optional and packaged as a secondary object.

## `sources/bpf-next/drivers/net/phy/realtek/Makefile`
- Purpose: build rules for the Realtek PHY module.
- Important symbols: composite object `realtek.o` is built from `realtek_main.o` and conditionally `realtek_hwmon.o`.
- Integration role: keeps hwmon support link-time optional behind `CONFIG_REALTEK_PHY_HWMON`.
- Risks: maintenance alignment with Kconfig/source naming.
- Study notes: useful for understanding that `realtek_hwmon.c` is not standalone.

## `sources/bpf-next/drivers/net/phy/realtek/realtek.h`
- Purpose: minimal shared header for Realtek PHY code.
- Important symbols: declaration of `rtl822x_hwmon_init(struct phy_device *phydev)`.
- Integration role: exposes the hwmon init hook to the main Realtek driver without leaking unrelated definitions.
- Risks: none.
- Study notes: this file exists purely as a narrow interface boundary.

## `sources/bpf-next/drivers/net/phy/realtek/realtek_hwmon.c`
- Purpose: hwmon adapter for RTL822x PHY temperature sensing and over-temperature threshold reporting.
- Important symbols: vendor registers `RTL822X_VND2_TSALRM`, `TSSR`, `TSRR`; `rtl822x_hwmon_get_temp()` converts 10-bit signed-ish raw values to millidegrees Celsius; `rtl822x_hwmon_read()` serves `temp_input` and `temp_max`; `rtl822x_hwmon_init()` clears alarm bits and registers the hwmon device.
- Dependencies: hwmon core, phylib MMD access, and the `realtek.h` declaration.
- Integration role: optional monitoring companion to the main Realtek PHY driver, exposing temperature and throttle threshold via standard hwmon APIs.
- Risks: reads do not check for negative MDIO return values before masking/shifting; that could convert read errors into bogus temperatures unless callers guarantee successful accesses elsewhere.
- Study notes: the reported `temp_max` is not just a sensor limit; the comment says the chip drops to 1G when exceeded, so it is a functional thermal throttling threshold.
