## `sources/bpf-next/drivers/net/phy/Kconfig`
- Purpose: top-level Kconfig for PHY infrastructure and per-vendor PHY drivers. It defines core enablement (`PHYLIB`, `PHYLINK`, `SWPHY`, `SFP`, `FIXED_PHY`, `PHY_PACKAGE`) and then the selectable driver inventory.
- Important configuration: many drivers are simple `tristate`s, but some encode real build/runtime coupling: `PHYLINK` selects `PHYLIB` and `SWPHY`; `SFP` depends on `I2C && PHYLINK`; `RUST_PHYLIB_ABSTRACTIONS` gates Rust PHY drivers and requires built-in `PHYLIB=y`; `AX88796B_RUST_PHY` switches the Asix implementation flavor; `BCM54140_PHY`, `MICREL_PHY`, `MICROSEMI_PHY`, `NXP_*` options pull in hwmon/PTP/MACSEC-related helpers.
- Integration/risk notes: this file is the feature matrix for the entire subtree, including nested vendor submenus via `source`. Study the hidden symbols (`BCM_NET_PHYLIB`, `BCM_NET_PHYPTP`, `OPEN_ALLIANCE_HELPERS`) because several drivers rely on `select` rather than direct user choice.

## `sources/bpf-next/drivers/net/phy/Makefile`
- Purpose: binds Kconfig symbols to concrete objects and subdirectories; `libphy-y` defines the common PHY core object set, while `obj-$(CONFIG_...)` wires optional drivers and helpers.
- Important wiring: `stubs.o` is always built when `CONFIG_PHYLIB` exists; `libphy` conditionally absorbs `swphy.o`, LED triggers, and Open Alliance helpers; directory-level builds exist for `aquantia/`, `mediatek/`, `mscc/`, `qcom/`, and `realtek/`; `nxp-c45-tja.o` is a composed object with optional MACsec companion code.
- Integration/risk notes: the Asix path is build-time swappable between C and Rust with `ifdef CONFIG_AX88796B_RUST_PHY`. This file is the authoritative map from Kconfig symbol to module/object name, so it is the first place to check when a driver is “enabled” but not linked.

## `sources/bpf-next/drivers/net/phy/adin.c`
- Purpose: C22-based driver for ADIN1200/ADIN1300 industrial PHYs, covering interface-mode setup, ethtool tunables, interrupts, vendor-MMD translation, stats, and cable test support.
- Important symbols: large vendor register map; `adin_rgmii_delays` and `adin_rmii_fifo_depths` convert DT properties into register values; `adin_clause45_mmd_map` emulates selected C45 MMD accesses over the ADIN1300 extended C22 window; `adin_priv` stores accumulated HW counters.
- Dependencies/integration: built under `CONFIG_ADIN_PHY`, plugged into phylib via `module_phy_driver(adin_driver)`, depends heavily on phylib helpers (`genphy_*`, `phy_*_mmd`) and firmware-independent DT properties such as `adi,rx-internal-delay-ps`, `adi,phy-output-clock`, and `adi,low-cmode-impedance`.
- Risks/study notes: `adin_get_stat()` accumulates raw register reads into software totals, so understanding whether each hardware counter is latched, clear-on-read, or monotonic matters. The C45-over-C22 translation table is intentionally partial; unsupported MMD/register pairs fail hard with `-EINVAL`.

## `sources/bpf-next/drivers/net/phy/adin1100.c`
- Purpose: Clause 45 driver for ADIN1100/1110/2111 10BASE-T1L PHYs, handling autoneg/forced mode, TX amplitude policy, interrupts, suspend/resume, loopback, and SQI reporting.
- Important symbols: `adin_priv` tracks whether 2.4V TX is supported/requested; `adin_config_aneg()` switches between forced-mode programming and normal 10BASE-T1L advertisement bits; `adin_mse_sqi_map` converts measured MSE into 0..7 SQI.
- Dependencies/integration: uses `genphy_c45_*` helpers, device properties (`phy-10base-t1l-2.4vpp`), and vendor MMD registers under `MDIO_MMD_VEND1/VEND2`. Probe allocates only minimal private state, so most behavior is register-driven.
- Risks/study notes: `adin_get_sqi()` reads `ADIN_MSE_VAL` via `phy_read_mmd(phydev, MDIO_STAT1, ADIN_MSE_VAL)`, which is unusual because `MDIO_STAT1` is normally a register constant, not an MMD devad; that path deserves verification. Forced-mode support also branches on DT policy and capability bits, so link bring-up debugging should start there.

## `sources/bpf-next/drivers/net/phy/air_en8811h.c`
- Purpose: driver for Airoha EN8811H and AN8811HB 2.5G PHYs, including firmware download, PBUS register access, LED offload, CKO clock provider registration, polarity configuration, autoneg, status decoding, and interrupt clearing.
- Important symbols: firmware filenames/constants (`EN8811H_MD32_*`, `AN8811HB_MD32_*`), PBUS helpers (`air_buckpbus_reg_*`, `air_write_buf()`), `en8811h_priv` for firmware version/LED/clock state, and dual `config_init` paths for EN vs AN silicon.
- Dependencies/integration: depends on phylib C45 support, firmware loader, common clock, PHY common property helpers, and vendor DT/fwnode polarity properties. Probe loads firmware immediately, marks missing `mmds_present` bits, initializes LED defaults, and may export a clock provider from the PHY node.
- Risks/study notes: firmware is not optional for bring-up here. `air_write_buf()` assumes blobs are 4-byte chunkable, and several PBUS reads in CRC-check paths ignore return values. Suspend/resume rely on clock context save/restore plus standard genphy PM; understanding that interaction is important if CKO state goes missing.

## `sources/bpf-next/drivers/net/phy/amd.c`
- Purpose: minimal phylib driver for AMD/Altima AM79C874 and AC101L PHYs with interrupt support.
- Important symbols: `MII_AM79C_IR` and related mask/status bits define the entire device-specific behavior; `am79c_ack_interrupt()` clears both standard and vendor interrupt state.
- Dependencies/integration: entirely phylib/C22-based, using `config_intr` and `handle_interrupt` only. No private data, no custom status/aneg logic.
- Risks/study notes: behavior is intentionally thin; if link issues appear, most resolution will come from generic phylib paths rather than this driver. Interrupt semantics are the only vendor-specific surface here.

## `sources/bpf-next/drivers/net/phy/aquantia/Kconfig`
- Purpose: single feature gate for Aquantia PHY support.
- Important configuration: `AQUANTIA_PHY` is a `tristate`, selects `CRC_ITU_T`, and covers AQ1202/AQ2104/AQR105/AQR405 per the help text.
- Integration/risk notes: the subtree actually supports many more IDs in `aquantia_main.c` than the help text mentions, so the help is not exhaustive. `CRC_ITU_T` is selected because firmware loading computes mailbox/image CRCs.

## `sources/bpf-next/drivers/net/phy/aquantia/Makefile`
- Purpose: builds the Aquantia composite module from main, firmware, and LED logic, with hwmon compiled in only when enabled.
- Important wiring: `aquantia-objs` always includes `aquantia_main.o`, `aquantia_firmware.o`, and `aquantia_leds.o`; `aquantia_hwmon.o` is conditional on `CONFIG_HWMON`; `obj-$(CONFIG_AQUANTIA_PHY)` emits `aquantia.o`.
- Integration/risk notes: this layout matches the source split: core driver, firmware loader, LED helper, and optional sensor frontend. HWMON reachability is handled both here and in the header stubs.

## `sources/bpf-next/drivers/net/phy/aquantia/aquantia.h`
- Purpose: shared register definitions, firmware fingerprint helpers, stats descriptors, private structs, and helper prototypes for the Aquantia subtree.
- Important symbols: vendor MMD register namespaces (`VEND1_GLOBAL_*`, thermal/LED/int registers), firmware fingerprint packing macros, `aqr107_hw_stats[]`, `aqr_global_cfg_regs[]`, `enum aqr_rate_adaptation`, and `struct aqr107_priv`.
- Dependencies/integration: consumed by all Aquantia C files; it also hides `aqr_hwmon_probe()` behind `IS_REACHABLE(CONFIG_HWMON)` and exposes firmware/LED/reset helpers to `aquantia_main.c`.
- Risks/study notes: this header encodes a lot of ABI knowledge, especially firmware identity and host-interface mapping. The `aqr107_priv` fields explain several cross-file behaviors: stats shadowing, firmware-based interface translation, LED polarity persistence, and delayed global-config readiness.

## `sources/bpf-next/drivers/net/phy/aquantia/aquantia_firmware.c`
- Purpose: loads Aquantia firmware either from an NVMEM cell named `firmware` or from a filesystem blob named by `firmware-name`, validates it, writes DRAM/IRAM through the PHY mailbox, and releases the on-chip microcontroller.
- Important symbols: `aqr_fw_header`, `aqr_fw_validate_get()` bounds checks, endian helpers for BE16/LE16/LE24 parsing, `aqr_fw_load_memory()` with rolling CRC-ITU validation, and `aqr_fw_boot()` which interprets primary/header offsets.
- Dependencies/integration: called from `aqr107_probe()` before normal configuration. It depends on `crc-itu-t`, `firmware`, `nvmem`, unaligned access helpers, and shared mailbox register definitions from `aquantia.h`.
- Risks/study notes: this is one of the more defensive loaders in the set; it validates offsets and alignment before touching hardware. Error handling around individual `phy_write_mmd()` calls is lighter than the structural validation, so bus write failures may surface later than ideal.

## `sources/bpf-next/drivers/net/phy/aquantia/aquantia_hwmon.c`
- Purpose: optional hwmon frontend exposing PHY temperature, thresholds, and alarm bits through Linux hwmon.
- Important symbols: `aqr_hwmon_get()/set()` translate the PHY’s signed fixed-point 1/256 C format to millidegrees; `aqr_hwmon_read()/write()` map hwmon attributes onto thermal provision/status registers.
- Dependencies/integration: compiled only when `CONFIG_HWMON` is reachable; `aqr_hwmon_probe()` sanitizes the MDIO device name into an alphanumeric hwmon name and registers the device with standard hwmon ops.
- Risks/study notes: temperature input is gated by `VEND1_THERMAL_STAT2_VALID`, returning `-EBUSY` until the reading is valid. The channel model is intentionally small: one temperature channel plus threshold/alarm controls.

## `sources/bpf-next/drivers/net/phy/aquantia/aquantia_leds.c`
- Purpose: LED offload helper layer for Aquantia PHYs, implementing brightness, trigger capability filtering, trigger read/write, and polarity handling.
- Important symbols: `supported_triggers` defines the accepted netdev LED trigger space; `aqr_phy_led_hw_control_set/get()` translate between trigger bitmaps and `VEND1_GLOBAL_LED_PROV_*` bits; polarity is carried through `aqr107_priv` so reset can restore it.
- Dependencies/integration: these helpers are called directly from the `.led_*` hooks in `aquantia_main.c`. Register addresses and `AQR_MAX_LEDS` come from the shared header.
- Risks/study notes: active-low/high requests are remembered in software, not read back from hardware, so reset recovery depends on `aqr_gen1_config_init()` running. Trigger support is permissive for combinations, but only within the declared bitmap.

## `sources/bpf-next/drivers/net/phy/aquantia/aquantia_main.c`
- Purpose: main Aquantia phylib driver for a broad ID set, covering feature discovery, autoneg/forced mode, link-state decoding, firmware fingerprinting, host-interface translation, tunables, stats, LEDs, in-band config, suspend/resume, and model-specific init layers.
- Important symbols: `aqr107_probe()` loads firmware and hwmon; `aqr_gen1/2/3/4_config_init()` model the family evolution; `aqr_translate_interface()` uses firmware fingerprinting to reinterpret certain AQR412C USXGMII images as `10G_QXGMII`; `aqr_gen2_read_global_syscfg()` and `aqr_gen2_fill_interface_modes()` derive host-side interface/rate-adaptation modes from firmware-programmed global config registers.
- Dependencies/integration: central dispatcher for the Aquantia subtree; it relies on helpers from `aquantia_firmware.c`, `aquantia_leds.c`, `aquantia_hwmon.c`, shared header metadata, and many phylib generic C45 helpers. Per-model `phy_driver` entries selectively compose those pieces.
- Risks/study notes: the driver depends heavily on firmware-preserved state, especially interface mode discovery and fingerprint-based quirks. `aqr107_config_mdi()` reads a DT property named `marvell,mdi-cfg-order`, which is notable in an Aquantia driver and worth checking when debugging board data.

## `sources/bpf-next/drivers/net/phy/as21xxx.c`
- Purpose: Aeonsemi AS21xxx driver with unusual firmware-first identification, IPC command transport, firmware version reporting, PTP clock enable, rate-adaptation enable, custom link-status decoding, and LED control.
- Important symbols: generic pre-firmware ID `PHY_ID_AS21XXX`, firmware boot path (`aeon_firmware_load()/boot()`), IPC protocol (`VEND1_IPC_*`, parity synchronization, `aeon_ipc_send_msg()`), and `as21xxx_match_phy_device()` which can load firmware during driver matching to obtain the final model ID.
- Dependencies/integration: uses phylib C45 access, firmware loader via DT `firmware-name`, mutex-protected IPC state in `as21xxx_priv`, and phylib LED hooks. The first `phy_driver` entry exists only to catch the generic ID and trigger firmware loading.
- Risks/study notes: matching depends on probe order and on side effects inside `match_phy_device()`, which is unusual and fragile. There are visible edge cases worth checking: LED index guards use `index > AEON_MAX_LEDS` even though valid indices are `0..4`, and forced-speed decoding masks with `VEND1_SPEED_STATUS` instead of the narrower `VEND1_SPEED_MASK`.

## `sources/bpf-next/drivers/net/phy/ax88796b.c`
- Purpose: Asix PHY driver with a reset workaround and an AX88772A-specific link-status workaround.
- Important symbols: `asix_soft_reset()` clears BMCR before invoking the generic reset because some Asix PHYs require a reset-bit toggle; `asix_ax88772a_read_status()` falls back to BMCR-derived speed/duplex when `MII_LPA` is spuriously zero; `asix_ax88772a_link_change_notify()` reinitializes the PHY on link loss to flush stale LPA state.
- Dependencies/integration: plain phylib/C22 driver, with one internal-PHY flavor for AX88772A/C and one generic model-match entry for AX88796B.
- Risks/study notes: the AX88772A workaround is intentionally partner-specific and stateful; debugging should compare behavior against the AX88772C path, which does not need the custom read-status logic.

## `sources/bpf-next/drivers/net/phy/ax88796b_rust.rs`
- Purpose: Rust reimplementation of the Asix driver, selected by Kconfig as a reference/alternate implementation.
- Important symbols: `kernel::module_phy_driver!` registers three Rust `Driver` impls; `asix_soft_reset()` mirrors the C reset workaround; `PhyAX88772A::read_status()` and `link_change_notify()` closely reproduce the AX88772A logic from the C driver.
- Dependencies/integration: requires Rust phylib abstractions and is mutually selected in the parent `Makefile` instead of `ax88796b.o`. It uses `kernel::net::phy` C22 abstractions and UAPI constants rather than direct C helpers.
- Risks/study notes: behavior is intentionally near-parity with the C file, so divergence review should be line-by-line. This is a useful study target for how Linux Rust PHY drivers map common phylib concepts into traits and typed methods.

## `sources/bpf-next/drivers/net/phy/bcm-cygnus.c`
- Purpose: Broadcom Cygnus/Omega internal PHY driver built on the shared Broadcom PHY library, adding AFE bring-up, EEE/APD policy, downshift handling, resume reinit, and statistics for Omega.
- Important symbols: `bcm_cygnus_afe_config()` programs analog front-end workarounds; `bcm_cygnus_config_init()` enables interrupts, AFE config, EEE, and APD; `bcm_omega_config_init()` applies revision-based 28nm tuning and disables EEE when downshift/wirespeed is enabled; `bcm_omega_phy_priv` stores stat shadows.
- Dependencies/integration: heavily depends on `bcm-phy-lib.h` helpers for interrupt, AFE, downshift, EEE, APD, and stat collection. Two `phy_driver` entries share the file but have different capability mixes.
- Risks/study notes: Cygnus/Omega resume paths intentionally redo configuration because suspend loses analog/setup state. `bcm_cygnus_resume()` ignores the return value of `genphy_resume()`, so PM error propagation there is weaker than elsewhere.

## `sources/bpf-next/drivers/net/phy/bcm-phy-lib.c`
- Purpose: shared Broadcom PHY helper library covering EXP/RDB/shadow/misc register access, interrupt handling, APD/EEE/downshift policy, stats, cable test, WOL, LED brightness, and Long-Reach Ethernet configuration.
- Important symbols: the `__bcm_*` helpers are raw MDIO operations, while `bcm_*` wrappers add MDIO bus locking; `bcm_phy_set_eee()`, `bcm_phy_downshift_*()`, `bcm_phy_get_stats()`, cable-test helpers, and `bcm_phy_set/get_wol()` are the major reusable behaviors consumed by vendor drivers.
- Dependencies/integration: exported with `EXPORT_SYMBOL_GPL` for other Broadcom PHY modules. It assumes broad familiarity with Broadcom-specific shadow/EXP/RDB addressing and standard phylib/ethtool cable-test and WOL interfaces.
- Risks/study notes: several helpers intentionally bridge multiple hardware access modes, especially cable test with legacy-vs-RDB switching. Stat collection is shadow-based and additive, so callers must preserve storage across reads if they want monotonic counters.

## `sources/bpf-next/drivers/net/phy/bcm-phy-lib.h`
- Purpose: public header for the Broadcom PHY helper library, exposing register aliases, inline selector helpers, function prototypes, and optional PTP stub wiring.
- Important symbols: `MISC_ADDR()` family for 28nm analog tuning registers, inline `bcm_phy_write/read_exp_sel()` selectors, and the exported helper prototypes used by `bcm-cygnus.c` and likely other Broadcom drivers outside this prompt.
- Dependencies/integration: ties together `brcmphy.h`, phylib, interrupt types, and optional `CONFIG_BCM_NET_PHYPTP` support through real or stubbed probe/config/stop functions.
- Risks/study notes: this header is the contract surface for Broadcom PHY reuse. When studying call chains, use it to distinguish generic helpers from model-specific code in the individual drivers.
