## `sources/bpf-next/drivers/net/phy/realtek/realtek_main.c`
Purpose: main Linux phylib driver for many Realtek PHY families, from 10/100 parts through 2.5G/5G/10G-capable devices and SFP-mode/internal variants.
Important symbols/config: large register map of paged/vendor MMD registers; `struct rtl821x_priv` stores DT-driven options like `realtek,aldps-enable`, `realtek,clkout-disable`, SSC toggles, clock handle, and saved interrupt mask; core helpers include `rtl821x_*page()`, interrupt ack/config handlers, RGMII delay setup, WoL, LED HW control, SerDes/inband/rate-matching setup, cable-test logic for RTL8224, and PHY matching helpers for ambiguous IDs.
Dependencies/integration: tightly coupled to phylib/genphy, MDIO Clause 22/45 access, ethtool cable-test/WoL/LED APIs, OF/device properties, `pm_wakeirq`, optional `CONFIG_REALTEK_PHY_HWMON`, and `module_phy_driver(realtek_drvs)` registration. The driver table is the integration hub that maps per-chip behavior into phylib callbacks.
Risks/study notes: heavy use of undocumented “magic” page/register writes means behavior is vendor-knowledge dependent; page save/restore discipline is critical; several paths bridge C22 and vendor MMD space for RTL822x and are easy to misread; `rtlgen_write_mmd()` visibly passes arguments to `rtlgen_write_vend2()` in the `MDIO_AN_EEE_ADV` case in a suspicious order, worth auditing; WoL/config helper paths also contain some unchecked low-level writes.

## `sources/bpf-next/drivers/net/phy/rockchip.c`
Purpose: PHY driver for Rockchip integrated Ethernet PHY, mainly adding analog/test-mode initialization and MDI/MDIX handling around genphy.
Important symbols/config: test-mode registers `SMI_ADDR_TST*`, `rockchip_init_tstmode()`, `rockchip_integrated_phy_analog_init()` writes analog amplitude (`WR_ADDR_A7CFG`), `rockchip_integrated_phy_config_init()` disables auto-MDIX by default, `rockchip_set_polarity()` maps ethtool MDI modes, and `rockchip_link_change_notify()` reapplies analog init on 10->100 transitions.
Dependencies/integration: standard phylib callbacks plus `link_change_notify`; registered via a single `phy_driver` entry for `INTERNAL_EPHY_ID`.
Risks/study notes: driver intentionally disables auto-MDIX due board issues, so polarity behavior is opinionated; analog init is retriggered only for `PHY_RUNNING && SPEED_100`; resume ignores `genphy_resume()` return value and always reruns init.

## `sources/bpf-next/drivers/net/phy/sfp-bus.c`
Purpose: shared SFP bus coordinator between an SFP socket implementation and an upstream MAC/PHY consumer.
Important symbols/config: `struct sfp_bus` stores kref/list/fwnode identity, socket ops, upstream ops, attached PHY, start/registered state, and parsed `sfp_module_caps`; capability parsing lives in `sfp_module_parse_*()` and `sfp_select_interface()`.
Dependencies/integration: depends on `phylink` link mode helpers, firmware-node references (`sfp` phandle), rtnl for registration sequencing, and exported APIs such as `sfp_bus_find_fwnode()`, `sfp_bus_add_upstream()`, `sfp_register_socket()`, `sfp_add_phy()`, `sfp_module_insert()`.
Risks/study notes: registration completes only when both socket and upstream sides exist, so attach ordering matters; refcount/list lifetime is mutex-protected and subtle; capability inference is EEPROM-field driven and conservative when connector/compliance data are ambiguous.

## `sources/bpf-next/drivers/net/phy/sfp.c`
Purpose: full SFP cage/socket driver implementing GPIO/I2C access, EEPROM parsing, module quirks, optional MDIO-over-I2C PHY discovery, hwmon, and the main module/device/link state machines.
Important symbols/config: `struct sfp` is the central runtime object; state enums split module/device/main state; transport abstraction chooses raw I2C vs SMBus byte ops; `sfp_sm_*()` functions drive insertion, power mode, PHY probing, LOS/TX_FAULT handling, and upstream notifications; quirk tables adjust capability parsing and hardware behavior for many vendor modules; `sfp_hwmon_*()` exposes DOM/DDM data when available.
Dependencies/integration: uses GPIO descriptors/IRQs, I2C, mdio-i2c, phylib, platform driver binding via `sff,sff`/`sff,sfp`, rtnl, debugfs, and the bus-side API from `sfp-bus.c`.
Risks/study notes: concurrency is nontrivial across `st_mutex`, `sm_mutex`, workqueues, and rtnl; module behavior is highly quirk-driven; some modules force byte-at-a-time EEPROM access, which disables/coarsens features; Cotsworks fixup rewrites EEPROM contents in-place; PHY probing depends on inferred MDIO protocol and retry timing, especially for RollBall/Realtek-emulated modules.

## `sources/bpf-next/drivers/net/phy/sfp.h`
Purpose: private interface between the SFP socket implementation and SFP bus layer.
Important symbols/config: `struct sfp_quirk` separates capability overrides (`support`) from runtime fixups (`fixup`); `struct sfp_socket_ops` defines attach/start/stop and EEPROM/info callbacks; exported declarations cover PHY attach/detach, link up/down, module lifecycle, and socket registration.
Dependencies/integration: includes kernel `linux/sfp.h` types and is consumed by both `sfp.c` and `sfp-bus.c`.
Risks/study notes: minimal but central ABI inside this subsystem; understanding these ops clarifies how `sfp.c` and upstream consumers handshake.

## `sources/bpf-next/drivers/net/phy/smsc.c`
Purpose: shared SMSC/Microchip PHY driver code for LAN83C185/LAN8187/LAN8700/LAN8710/LAN874x families, adding interrupt control, EDPD tuning, MDI/MDIX handling, stats, and WoL.
Important symbols/config: `struct smsc_phy_priv` stores EDPD policy and WoL mode; `smsc_phy_probe()` allocates it and reads `smsc,disable-energy-detect`; `lan87xx_read_status()` implements EDPD wake workaround; `lan87xx_config_aneg()` and `lan87xx_phy_config_init()` manage MDIX override; `lan874x_*wol*()` programs pattern/magic/unicast wake filters via PCS MMD registers.
Dependencies/integration: depends on phylib/genphy, ethtool tunables/statistics/WoL APIs, optional 50 MHz refclk from firmware, and `linux/smscphy.h` register definitions.
Risks/study notes: EDPD behavior changes between poll and IRQ modes; WoL support is only on LAN874x-like parts and limited to one pattern filter; some helpers ignore `stat.bits` and expose raw register counters; the driver mixes vendor strap assumptions with runtime overrides to force a known MDIX default.

## `sources/bpf-next/drivers/net/phy/ste10Xp.c`
Purpose: basic PHY driver for STMicroelectronics STe101p/100p parts.
Important symbols/config: `ste10Xp_config_init()` issues BMCR reset and busy-polls until completion; `ste10Xp_config_intr()` and `ste10Xp_handle_interrupt()` use `MII_XCIIS`/`MII_XIE` with `MII_XIE_DEFAULT_MASK`.
Dependencies/integration: thin phylib wrapper with two `phy_driver` entries and standard suspend/resume.
Risks/study notes: reset loop has no timeout, so a wedged PHY could spin indefinitely; otherwise behavior is straightforward.

## `sources/bpf-next/drivers/net/phy/stubs.c`
Purpose: built-in stub anchor for `CONFIG_PHYLIB=m`, letting built-in code indirect through a module-provided `struct phylib_stubs`.
Important symbols/config: single exported global `const struct phylib_stubs *phylib_stubs`.
Dependencies/integration: relies on `linux/phylib_stubs.h`; no logic beyond symbol export.
Risks/study notes: effectively ABI glue; correctness depends on external initialization of the pointer.

## `sources/bpf-next/drivers/net/phy/swphy.c`
Purpose: software emulation of a fixed PHY’s Clause 22 register set from `struct fixed_phy_status`.
Important symbols/config: `struct swmii_regs` tables encode speed/duplex capability bit patterns; `swphy_validate_state()` checks representability; `swphy_read_reg()` synthesizes BMCR/BMSR/LPA/STAT1000/ESTATUS and deliberately rejects Clause 45-over-Clause 22 emulation.
Dependencies/integration: used by fixed-PHY support, relies on `linux/phy_fixed.h` status representation.
Risks/study notes: only a small register subset is modeled; unsupported regs return `0xffff` or `-1`, so consumers must not expect a full PHY image; speed validation only matters when link is up.

## `sources/bpf-next/drivers/net/phy/swphy.h`
Purpose: header for the software PHY emulator.
Important symbols/config: declares `swphy_validate_state()` and `swphy_read_reg()` against opaque `struct fixed_phy_status`.
Dependencies/integration: consumed by fixed-PHY code; no standalone logic.
Risks/study notes: purely declarative, but this is the narrow API surface for software MII emulation.

## `sources/bpf-next/drivers/net/phy/teranetics.c`
Purpose: driver for Teranetics TN2020 10G PHY with copper/fiber mode distinction.
Important symbols/config: `teranetics_aneg_done()` checks vendor MMD reg 93 to decide whether to trust copper autoneg status; `teranetics_read_status()` hardcodes 10G/full and, for copper-like mode, validates PHYXS lane sync/alignment and AN link status.
Dependencies/integration: Clause 45 phylib path, `gen10g_config_aneg`, custom `match_phy_device()` against C45 device ID lane 3.
Risks/study notes: status model is minimal and assumes full-duplex 10G always; vendor register 93 is magic and undocumented here; fiber mode effectively reports AN done unconditionally.

## `sources/bpf-next/drivers/net/phy/uPD60620.c`
Purpose: simple Renesas uPD60620 PHY driver.
Important symbols/config: `upd60620_config_init()` writes special modes register `PHY_SPM` to enable “all speeds, HD in parallel detect”; `upd60620_read_status()` reads `PHY_PHYSCR` for negotiated speed/duplex and `MII_LPA` for pause resolution.
Dependencies/integration: standard phylib callbacks with a single PHY ID/mask.
Risks/study notes: driver bypasses generic status parsing and relies on vendor special-status bits; no interrupt/suspend specialization is provided.

## `sources/bpf-next/drivers/net/phy/vitesse.c`
Purpose: multi-PHY Vitesse/Microsemi driver covering older VSC82xx and newer VSC73xx/VSC738x/VSC739x/VSC8662 parts, including page access, skew, downshift, in-band control, MDIX, and interrupt support.
Important symbols/config: notable helpers are `vsc824x_config_init()`/`vsc8601_config_init()` for RGMII skew, `vsc8662_config_inband()` for MAC-side AN bypass, `vsc73xx_*downshift*()` ethtool tunables, `vsc73xx_mdix_*()`, and several `vsc738x/vsc739x` init sequences full of undocumented register writes.
Dependencies/integration: uses phylib, ethtool tunables, page read/write hooks, and a large `phy_driver` table keyed by many PHY IDs.
Risks/study notes: many initialization sequences are opaque “application note” magic; some config paths ignore intermediate write errors because helpers return `void` or do not check all writes; forced 10/100 configuration uses reserved-page auto-cross logic that is easy to regress.

## `sources/bpf-next/drivers/net/phy/xilinx_gmii2rgmii.c`
Purpose: MDIO driver for the Xilinx GMII-to-RGMII converter that wraps an attached PHY and mirrors link speed into the converter register.
Important symbols/config: `struct gmii2rgmii` stores original PHY device/driver, a copied `conv_phy_drv`, and converter MDIO device; `xgmiitorgmii_configure()` programs register `0x10`; probe resolves `phy-handle`, grabs optional clock, clones the underlying PHY driver, and overrides `read_status`/`set_loopback`.
Dependencies/integration: depends on OF `phy-handle`, mdio/phylib, and an existing underlying PHY driver being already bound.
Risks/study notes: this driver mutates `phy_dev->drv` in place and does not show a restore/remove path, so lifetime coupling is delicate; converter register reads/writes ignore error handling; behavior assumes underlying speed reporting remains authoritative.

## `sources/bpf-next/drivers/net/plip/Kconfig`
Purpose: Kconfig entry for enabling the PLIP parallel-port networking driver.
Important symbols/config: `config PLIP` is tristate and depends on `PARPORT`; help text explains mode 0 vs mode 1 cables, legacy interoperability, documentation locations, and module name `plip`.
Dependencies/integration: build-time only, wiring PLIP into the kernel configuration menu.
Risks/study notes: purely descriptive, but useful for understanding supported hardware assumptions and historical constraints of the PLIP stack.

## `sources/bpf-next/drivers/net/plip/Makefile`
Purpose: build rule for the PLIP driver.
Important symbols/config: `obj-$(CONFIG_PLIP) += plip.o`.
Dependencies/integration: ties `CONFIG_PLIP` from Kconfig to the object built in this directory.
Risks/study notes: no logic beyond the standard kbuild mapping.
