## `sources/bpf-next/drivers/net/phy/marvell.c`
- Purpose: large Clause 22 Marvell PHY driver covering many 10/100/1000 parts and switch-embedded PHYs. It centralizes page-based register access, autoneg/status handling, errata workarounds, WOL, LEDs, cable diagnostics, hwmon temperature support, tunables, and per-PHY registration in `marvell_drivers[]`.
- Important symbols/config: page selectors (`MII_MARVELL_*_PAGE`), interrupt regs (`MII_M1011_IEVENT/IMASK`), downshift controls for 1011/1111 families, RGMII delay bits, VCT5/VCT7 cable-test register sets, WOL/LED/temp sensor registers, `struct marvell_priv` for stats/hwmon/cable-test state, and `marvell_hw_stats[_simple]`.
- Dependencies: uses phylib heavily (`genphy_*`, `phy_*`, `phy_modify_paged*`, ethtool tunables/stats, WOL, cable test APIs, `phy_port` attach hooks). OF support is optional via `marvell,reg-init`. HWMON support is gated by `CONFIG_HWMON`.
- Integration role: binds many PHY IDs via `module_phy_driver()`. Shared helpers implement common behaviors, while model-specific `config_init`, `config_aneg`, `resume`, cable-test, hwmon, and LED hooks tailor quirks. `m88e1510_attach_mii_port()` exposes serdes-side port capabilities to SFP/phylink-like consumers.
- Risks: this file is page-state sensitive; several paths intentionally leave the fiber page selected, so careless “restore page 0” changes can break combo PHYs. Many init paths write undocumented or errata “magic” values. Cable test and temp paths rely on timing/delays and repeated MDIO transactions. Stats are accumulative snapshots over wrapping HW counters.
- Study notes: track families by callback selection in `marvell_drivers[]`; then trace shared flows (`marvell_config_aneg`, `marvell_read_status`, `marvell_suspend/resume`). The most behavior-dense areas are combo copper/fiber handling, VCT diagnostics, and `CONFIG_HWMON` blocks.

## `sources/bpf-next/drivers/net/phy/marvell10g.c`
- Purpose: Clause 45 driver for Marvell Alaska X/M multi-gig PHYs (`88X3310`, `88X3340`, `88E2110`, `88E2111`) supporting copper/fiber link selection, MACTYPE/host-side serdes modes, downshift, EDPD, WOL, hwmon, and interface adaptation across SGMII/2.5G/5G/10G modes.
- Important symbols/config: PMA/PCS/VEND2 register maps (`MV_PMA_*`, `MV_PCS_*`, `MV_V2_*`), `struct mv3310_chip` strategy table for chip-family differences, `struct mv3310_mactype` mapping host-side mode semantics, `struct mv3310_priv` runtime state, firmware-version helpers (`MV_VERSION`), and match helpers that distinguish 1-port vs 4-port and 2110 vs 2111 variants.
- Dependencies: relies on Clause 45 phylib (`genphy_c45_*`, MMD reads/writes, PMA ability parsing), `phy_port` attachment, ethtool tunables, hwmon, WOL, and `phy_read_mmd_poll_timeout()`. Driver data selects chip-specific behavior.
- Integration role: `mv3310_probe()` validates mandatory MMDs, reads firmware version, powers the PHY down by default, initializes hwmon, and seeds supported host interfaces. `mv3310_config_init()` powers up, optionally reprograms MACTYPE from `host_interfaces`, derives possible interfaces, and enables EDPD/downshift. `mv3310_read_status()` chooses fiber-vs-copper view and updates `phydev->interface` dynamically for rate-matching vs switched-serdes modes.
- Risks: link behavior depends on opaque firmware revision; some features are explicitly gated (`has_downshift`). MACTYPE changes trigger resets and serdes reinit, so mismatched host capabilities can cause bring-up failures. Interface reporting is dynamic and tied to current speed, which can surprise upper layers if assumptions are static.
- Study notes: understand this file around three abstractions: chip-family vtable (`mv3310_chip`), MACTYPE selection/validation, and status/interface translation. The combo-port priority rule is documented in the header comment and explains many later decisions.

## `sources/bpf-next/drivers/net/phy/mdio-open-alliance.h`
- Purpose: header defining OPEN Alliance TC14 MDIO register addresses and bitfields for PLCA and advanced 10BASE-T1S diagnostics.
- Important symbols/config: PLCA register block (`MDIO_OATC14_PLCA_*`), field masks such as `MDIO_OATC14_PLCA_EN`, node count/ID fields, advanced diagnostic registers (`MDIO_OATC14_ADFCAP`, `MDIO_OATC14_HDD`, `MDIO_OATC14_DCQ_SQI`, `MDIO_OATC14_DCQ_SQIPLUS`), `OATC14_SQI_MAX_LEVEL`, and `enum oatc14_hdd_status`.
- Dependencies: includes `<linux/mdio.h>` for generic MDIO constants and `BIT`/`GENMASK` use. Assumes all OATC14 registers live in `MDIO_MMD_VEND2`.
- Integration role: pure ABI/header surface for PHY drivers implementing OPEN Alliance PLCA or diagnostics. No code, but register naming standardizes later driver logic and ethtool/netlink exposure.
- Risks: comments reference an external spec version/date, but this header hardcodes register meanings; if specs evolve, consumers must reconcile against these definitions.
- Study notes: useful as a map from standard terminology to bit-level MDIO encoding. The `enum oatc14_hdd_status` is the clearest semantic summary for harness-defect results.

## `sources/bpf-next/drivers/net/phy/mdio_bus.c`
- Purpose: core MDIO read/write/modify helpers for Clause 22 and Clause 45 transactions, plus per-address bus statistics accounting and exported convenience wrappers.
- Important symbols/config: `__mdiobus_read/write`, `__mdiobus_c45_read/write`, `__mdiobus_modify_changed`, `mdiobus_*_nested`, `mdiobus_*_modify[_changed]`, and `mdiobus_stats_acct()` which updates per-address `transfers/errors/reads/writes` under `u64_stats`.
- Dependencies: `struct mii_bus` callbacks (`read`, `write`, `read_c45`, `write_c45`), `trace/events/mdio.h` tracing, mutex-protected `bus->mdio_lock`, and kernel seqcount/u64_stats helpers.
- Integration role: shared low-level access layer for all PHY/MDIO drivers. Exported symbols are the standardized path upper phylib and drivers use to serialize accesses and gather statistics.
- Risks: unlocked `__mdiobus_*` variants require caller-held lock and must not run in interrupt context. Address bounds only check `addr >= PHY_MAX_ADDR`; callers still control semantics for devad/regnum. Stats are per-address only, not per-register.
- Study notes: distinction is simple but important: `__*` assumes lock held, plain helpers lock internally, `*_nested` avoids lockdep false positives for recursive bus use, and `*_modify_changed` returns change/no-change for restart logic.

## `sources/bpf-next/drivers/net/phy/mdio_bus_provider.c`
- Purpose: MDIO bus lifecycle/provider layer: alloc/register/free, bus/device matching, sysfs statistics exposure, bus scanning for C22/C45 PHYs, reset GPIO handling, and DT/fwnode linkage for discovered PHYs.
- Important symbols/config: `mdio_bus_class`, `mdio_bus_type`, sysfs stat attribute generators, `mdiobus_alloc_size()`, `__mdiobus_register()`, `mdiobus_unregister()`, `mdiobus_scan_*()`, `mdiobus_prevent_c45_scan()`, and OF helpers `of_mdiobus_find_phy()` / `of_mdiobus_link_mdiodev()`.
- Dependencies: bus/class/device core, GPIO reset, OF/fwnode helpers, `get_phy_device()`, `phy_device_register()`, and internal `mdio_map` ownership. Includes `phylib-internal.h`.
- Integration role: bus drivers call allocation/registration APIs here; auto-probing happens during `__mdiobus_register()`. The file also publishes aggregate/per-address statistics through sysfs for both bus devices and child MDIO devices.
- Risks: C45 scan can be intentionally skipped if certain Micrel C22 PHYs are present, because some mis-handle C45 transactions; that behavior can hide valid C45 devices on mixed buses. Error unwinding removes all discovered devices and may reassert reset GPIO. Bus state machine (`ALLOCATED/UNREGISTERED/REGISTERED/RELEASED`) is strict.
- Study notes: follow the state transitions first, then scan flow: optional bus reset GPIO, optional bus reset callback, C22 scan, optional C45 scan, then normal operation. The OF/swnode linking logic is important for auto-probed PHYs to still inherit firmware data.

## `sources/bpf-next/drivers/net/phy/mdio_device.c`
- Purpose: framework for non-PHY `mdio_device` objects and common MDIO driver registration, including optional reset GPIO/reset-controller handling.
- Important symbols/config: `mdio_device_create/register/remove/free`, `mdiobus_register_device()/mdiobus_unregister_device()`, `mdio_device_reset()`, per-device reset-property parsing in `mdio_device_register_reset()`, and generic bus callbacks `mdio_probe/remove/shutdown`.
- Dependencies: MDIO bus core, reset controller API, GPIO consumer API, firmware property reads for `reset-assert-us` / `reset-deassert-us`, and `mdio_bus_type`. Internal helpers come from `phylib-internal.h`.
- Integration role: wraps `struct device` creation and MDIO bus insertion for MDIO-managed devices. For PHY-flagged MDIO devices, registration asserts reset before probe and deasserts on probe entry.
- Risks: reset sequencing is stateful (`reset_state`) and shared across GPIO/reset-controller paths; wrong delays can break bring-up. `mdiobus_register_device()` only checks `mdio_map[addr]`, so address uniqueness is the main guard.
- Study notes: probe/remove policy is symmetrical: assert reset before binding, deassert for probe, reassert on probe failure or remove. This file is mostly infrastructure, not PHY behavior.

## `sources/bpf-next/drivers/net/phy/mdio_devres.c`
- Purpose: devres-managed wrappers for MDIO bus allocation and registration.
- Important symbols/config: `devm_mdiobus_alloc_size()`, `__devm_mdiobus_register()`, and `__devm_of_mdiobus_register()` plus internal `struct mdiobus_devres`.
- Dependencies: devres API, MDIO bus core, optional OF MDIO registration helpers.
- Integration role: lets platform drivers bind MDIO bus lifetime to parent device lifetime, avoiding manual unregister/free in remove paths.
- Risks: registration helpers require the bus to have already been allocated through the matching devres allocator; otherwise they warn and fail with `-EINVAL`.
- Study notes: this file is intentionally thin; the only real logic is pairing the free and unregister actions with the same stored `struct mii_bus *`.

## `sources/bpf-next/drivers/net/phy/mediatek/Kconfig`
- Purpose: Kconfig entries for MediaTek PHY support split into built-in 2.5G, external gigabit, and SoC gigabit PHY families, plus shared library symbol `MTK_NET_PHYLIB`.
- Important symbols/config: `CONFIG_MEDIATEK_2P5GE_PHY`, `CONFIG_MEDIATEK_GE_PHY`, `CONFIG_MEDIATEK_GE_SOC_PHY`, and hidden `CONFIG_MTK_NET_PHYLIB`.
- Dependencies: architecture gating differs by driver: built-in 2.5G depends on MediaTek ARM64 or `COMPILE_TEST`; SoC gigabit additionally depends on `NVMEM_MTK_EFUSE` for calibration-capable platforms and selects `PHY_PACKAGE`.
- Integration role: controls which object files from the MediaTek PHY directory build, and forces common helper library selection where needed.
- Risks: SoC PHY support is tied to efuse/NVMEM availability and architecture conditions; enabling the symbol on unsupported platforms is intentionally restricted.
- Study notes: the help text explains driver boundaries: 2.5G built-in firmware-loaded PHYs, non-built-in gig PHYs like mt7530/mt7531, and SoC-integrated PHYs needing calibration.

## `sources/bpf-next/drivers/net/phy/mediatek/Makefile`
- Purpose: object selection for MediaTek PHY drivers.
- Important symbols/config: `obj-$(CONFIG_MEDIATEK_2P5GE_PHY) += mtk-2p5ge.o`, `obj-$(CONFIG_MEDIATEK_GE_PHY) += mtk-ge.o`, `obj-$(CONFIG_MEDIATEK_GE_SOC_PHY) += mtk-ge-soc.o`, and `obj-$(CONFIG_MTK_NET_PHYLIB) += mtk-phy-lib.o`.
- Dependencies: direct mapping from Kconfig symbols to compilation units.
- Integration role: ensures shared helper library `mtk-phy-lib.o` can build independently of specific PHY frontends when selected.
- Risks: none beyond standard Kbuild coupling.
- Study notes: use this together with Kconfig to see which drivers rely on the shared MediaTek PHY helper layer.

## `sources/bpf-next/drivers/net/phy/mediatek/mtk-2p5ge.c`
- Purpose: driver for MediaTek built-in 2.5GbE PHY on MT7988, including firmware download, MediaTek-specific autoneg/status handling, rate-matching semantics, and LED control through shared helper APIs.
- Important symbols/config: PHY ID `MTK_2P5GPHY_ID_MT7988`, firmware constants (`MT7988_2P5GE_PMB_FW*`), MCU CSR region and `MD32_EN_CFG`, vendor/MMD register bits for LPI and firmware host commands, `PHY_AUX_CTRL_STATUS` speed decoding, and the `mtk_2p5gephy_driver[]` registration.
- Dependencies: firmware loader, direct MMIO (`ioremap`, `readw/writew`, `writel`) into PHY memory regions, phylib Clause 45 helpers, and MediaTek shared helpers from `"mtk.h"` for token-ring tweaks and LED operations.
- Integration role: `probe()` patches `mmds_present`, loads firmware into the PHY MCU, sets LED defaults/pinctrl, allocates private state, and initializes shared LED bookkeeping. `config_init()` validates `PHY_INTERFACE_MODE_INTERNAL`, enables downshift, and applies MediaTek-specific DSP/NP tuning. `read_status()` intentionally uses C22 link update plus vendor speed register because the PHY raises C45 link too early.
- Risks: firmware loading is hardware-coupled and uses hardcoded MMIO addresses/sizes; failures or mismatched firmware size abort probe. Several MDIO writes in firmware load path ignore return values. The code assumes internal interface only.
- Study notes: the key nonstandard behavior is the firmware path plus mixed C45/C22 management: C45 for abilities/aneg, C22/vendor regs for 1000Base-T advertisement and resolved link speed.

## `sources/bpf-next/drivers/net/phy/mediatek/mtk-ge-soc.c`
- Purpose: driver for MediaTek/Airoha SoC gigabit PHYs (`MT7981`, `MT7988`, `AN7581`, `AN7583`) with extensive analog/EEE finetuning, efuse-driven calibration, package-shared LED polarity handling, and shared LED helper integration.
- Important symbols/config: many vendor register and token-ring field definitions, calibration enums (`CAL_ITEM`, `CAL_MODE`), shared/package structs (`mtk_socphy_shared`, `mtk_socphy_priv` via `mtk.h`), calibration helpers (`cal_cycle`, `rext_*`, `tx_*`, `start_cal`, `mt798x_phy_calibration`), finetune functions (`mt7981_phy_finetune`, `mt7988_phy_finetune`, `mt798x_phy_common_finetune`, `mt798x_phy_eee`), and per-model probe/config callbacks.
- Dependencies: nvmem for `phy-cal-data`, regmap/syscon and OF phandle lookup for MT7988 bootstraps, phylib package support (`devm_phy_package_join`, `phy_package_probe_once`, `phy_package_get_priv`), MediaTek helper APIs from `mtk.h`, and pinctrl for LED pin muxing.
- Integration role: `config_init()` applies per-chip analog/EEE tuning and calibration. `probe()` variants either allocate per-PHY private state or join a package for MT7988, read shared bootstrap polarity info, initialize LED state, and sometimes recalibrate immediately. `an7583_config_init()` just powers the PHY up because `BMCR_PDOWN` defaults on.
- Risks: calibration logic mixes efuse-derived values and software binary-search calibration with many magic constants and tight timing assumptions; breakage here is likely electrical/link-quality, not immediate compile-time failure. MT7988 LED polarity depends on shared package bootstrap bits and MDIO address-to-port mapping.
- Study notes: read this file in layers: shared calibration engine, per-chip finetune tables, EEE tuning, then probe/package/LED plumbing. The package-sharing path for MT7988 is the main structural difference from simpler PHY drivers.
