## `sources/bpf-next/drivers/net/phy/mxl-gpy.c`
- Purpose: MaxLinear GPY Clause 45 PHY driver family for GPY11x/21x/24x and MxL862x parts, covering link bring-up, interface switching, interrupts, WoL, hwmon temperature, LEDs, loopback, and PHY stats.
- Important symbols/config:
  - `struct gpy_priv` stores firmware version, mailbox lock, WoL state, RX error accumulator, and loopback cooldown timestamp.
  - `ver_need_sgmii_reaneg[]` gates an SGMII re-autoneg workaround by firmware version.
  - Register blocks are split across standard registers (`PHY_CTL1`, `PHY_MIISTAT`, `PHY_IMASK`) and vendor MMDs (`VSPEC1_*`, `VPSPEC2_*`).
- Dependencies:
  - Heavily uses phylib C45 helpers such as `genphy_c45_pma_read_abilities`, `genphy_c45_an_config_aneg`, `genphy_c45_check_and_restart_aneg`, `genphy_read_master_slave`.
  - Optional hwmon path depends on `CONFIG_HWMON`; temperature conversion differs for `MXL86252/MXL86282`.
- Integration role:
  - `gpy_probe()` initializes private state, reads firmware version, optionally disables IRQ support unless DT property `maxlinear,use-broken-interrupts` is present, and registers hwmon.
  - `gpy_config_aneg()` combines MDIX programming, C45 AN config, 1G advertisement setup, and firmware-specific SGMII restart workarounds.
  - `gpy_read_status()` derives speed/duplex from `PHY_MIISTAT`, switches SERDES mode between SGMII and 2500BASE-X, and refreshes MDIX/master-slave state.
  - `gpy_drivers[]` enumerates per-PHY variants, mostly reusing the same behavior with small `config_init`/loopback differences.
- Risks:
  - Interrupt handling contains a known stuck-low IRQ workaround using mailbox reads; timing-sensitive behavior is explicitly documented.
  - `gpy_update_mdix()` has an `else if` chain without braces; behavior is valid C but easy to misread during maintenance.
  - WoL writes MAC bytes via `phy_set_bits_mmd()`, so correctness depends on target registers being otherwise zero or compatible with OR-style programming.
- Study notes:
  - Read `gpy_config_aneg()`, `gpy_read_status()`, and `gpy_handle_interrupt()` together; they capture most device-specific behavior beyond generic phylib.
  - The LED API support is relatively complete: manual brightness, trigger mapping, and polarity control.

## `sources/bpf-next/drivers/net/phy/national.c`
- Purpose: Minimal driver for National Semiconductor `DP83865`, mainly interrupt support and vendor-specific initialization.
- Important symbols/config:
  - Interrupt registers: `DP83865_INT_STATUS`, `DP83865_INT_MASK`, `DP83865_INT_CLEAR`.
  - Vendor extended-memory access uses `NS_EXP_MEM_ADD`/`NS_EXP_MEM_DATA`.
  - `ALL_FALLBACK_ON` enables proprietary gigabit fallback behavior.
- Dependencies:
  - Uses plain phylib register access and `module_phy_driver`; no private state or custom status parsing.
- Integration role:
  - `ns_config_init()` enables gigabit fallback, disables 10BASE-T HDX loopback through extended memory, then ACKs interrupts.
  - `ns_config_intr()` and `ns_handle_interrupt()` provide standard IRQ mask/ack/trigger-machine plumbing.
- Risks:
  - `ns_exp_read()` returns `u8` but reads from `phy_read()`, so upper bits are discarded by design; callers here only touch small vendor fields.
  - Most vendor accesses ignore return values, reflecting an older/simple style.
- Study notes:
  - This file is a good example of a small “glue” PHY driver where the generic state machine does almost all link work.

## `sources/bpf-next/drivers/net/phy/ncn26000.c`
- Purpose: Driver for onsemi `NCN26000` 10BASE-T1S PHY, with PLCA support and custom link semantics.
- Important symbols/config:
  - `NCN26000_BCMR_LINK_CTRL_BIT` repurposes `BMCR_ANENABLE` as link control.
  - `NCN26000_BMSR_LINK_STATUS_BIT` repurposes `BMSR_ANEGCOMPLETE` as link-up indication.
  - `TO_TMR_DEFAULT` forces PLCA TO_TIMER to `32` as a hardware workaround.
- Dependencies:
  - Includes `mdio-open-alliance.h` and wires generic PLCA helpers: `genphy_c45_plca_get_cfg`, `genphy_c45_plca_set_cfg`, `genphy_c45_plca_get_status`.
- Integration role:
  - `config_init` patches the bad PLCA default.
  - `config_aneg` does not negotiate; it sets MDI defaults and brings the link up by writing BMCR.
  - `read_status` maps the device’s nonstandard BMSR bits into `phydev->link/speed/duplex`.
- Risks:
  - `ncn26000_handle_interrupt()` tests `(ret & NCN26000_REG_IRQ_STATUS) == 0`; that masks with register number `17`, not a bitmask. This looks suspicious and may under-filter or mis-handle IRQ causes.
  - Comments and several `//` style comments indicate newer code, but spelling/logic details should be reviewed carefully.
- Study notes:
  - This driver is a concrete example of phylib accommodating non-802.3-conventional semantics by overriding AN and status logic while reusing generic PLCA hooks.

## `sources/bpf-next/drivers/net/phy/nxp-c45-tja11xx-macsec.c`
- Purpose: MACsec offload implementation for NXP Clause 45 TJA11xx PHYs, exposing `macsec_ops` over vendor registers.
- Important symbols/config:
  - `struct nxp_c45_macsec` owns global SecY and TX SC bitmaps.
  - `struct nxp_c45_secy` tracks one offloaded SecY plus optional RX SC and SA list.
  - `struct nxp_c45_sa` models one TX/RX SA, selecting register bank A/B via `nxp_c45_sa_regs_get()`.
  - Register layout is memory-mapped through `VEND1_MACSEC_BASE`; helpers read/write 32-bit values using two 16-bit MMD transactions.
- Dependencies:
  - Depends on `net/macsec.h`, `net/dst_metadata.h`, and the enclosing PHY private struct from `nxp-c45-tja11xx.h`.
  - Runtime integration is through `phydev->macsec_ops` and interrupt cooperation with the main PHY driver.
- Integration role:
  - `nxp_c45_macsec_config_init()` enables MACsec/adapter blocks, adapter tag insertion, PN wrap threshold, and MKA EtherType filter.
  - `nxp_c45_mdo_*` methods implement the full MACsec lifecycle: SecY add/update/delete, RXSC/RXSA/TXSA management, stats retrieval, and TX tag insertion.
  - `nxp_c45_handle_macsec_interrupt()` processes PN-wrap interrupts per TX SC and calls `macsec_pn_wrapped()`.
- Risks:
  - State is maintained in linked lists plus bitmaps with no explicit lock in this file; correctness relies on MACsec/phylib call serialization.
  - `nxp_c45_mdo_dev_open()` enables MACsec via `nxp_c45_macsec_en(..., true)`, but the helper sets `MACSEC_CFG_BYPASS`; the naming vs bit semantics should be read carefully when debugging data-path state.
  - Several helpers ignore `nxp_c45_macsec_read/write()` return values in void functions, so transient MDIO failures can silently skew software/hardware state.
- Study notes:
  - Start with `nxp_c45_mdo_add_secy()`, `nxp_c45_mdo_add_txsa()`, `nxp_c45_mdo_add_rxsa()`, and `nxp_c45_handle_macsec_interrupt()`; these define the resource model.
  - The driver supports up to `TX_SC_MAX == 4` offloaded SecYs/TX SCs.

## `sources/bpf-next/drivers/net/phy/nxp-c45-tja11xx.c`
- Purpose: Main NXP Clause 45 PHY driver for TJA1103/1104/1120/1121, covering PHY mode setup, PTP timestamping, MACsec handoff, cable test, SQI, interrupts, and stats.
- Important symbols/config:
  - `struct nxp_c45_regmap` abstracts per-chip register layouts for PTP, cable test, and IRQ bits.
  - `struct nxp_c45_phy_data` binds a regmap plus chip-specific callbacks (`counters_enable`, timestamp fetchers, PTP enable/init, NMI handler).
  - `struct nxp_c45_phy` itself lives in the header and carries queues, PTP state, delays, flags, and MACsec state.
- Dependencies:
  - Uses phylib C45 helpers extensively (`genphy_c45_config_aneg`, `genphy_c45_pma_suspend/resume`, `genphy_c45_loopback`).
  - Optional features depend on `CONFIG_PTP_1588_CLOCK`, `CONFIG_NETWORK_PHY_TIMESTAMPING`, and `CONFIG_MACSEC`.
  - Delegates MACsec details to `nxp-c45-tja11xx-macsec.c`.
- Integration role:
  - `nxp_c45_probe()` allocates private state, inspects port abilities, conditionally installs `mii_timestamper` hooks and MACsec support.
  - `nxp_c45_config_init()` enables vendor config access, applies TJA1120 errata, sets the MAC/PHY interface mode, initializes counters/PTP/MACsec, and starts PHY operation.
  - `nxp_c45_handle_interrupt()` multiplexes link IRQ, PTP egress timestamp IRQ, chip-specific NMI sources, and MACsec IRQs.
  - Driver matching distinguishes MACsec-capable and non-MACsec variants through `match_phy_device`.
- Risks:
  - Many PTP register sequences ignore return codes inside helper paths; failures may surface as missing timestamps rather than explicit probe/config errors.
  - TJA1120 engineering-sample workarounds are scattered (`tja1120_get_hwtxts`, `tja1120_get_extts`, `tja1120_link_change_notify`, `nxp_c45_tja1120_errata`), so behavior is version-sensitive.
  - `nxp_c45_process_txts()` matches TX timestamps by sequence/domain/msg type; unmatched SKBs are warned and dropped from the queue only on match, so persistent mismatch can stall queued timestamps.
- Study notes:
  - For architecture, read in this order: `nxp_c45_phy_data`/regmaps, `nxp_c45_probe()`, `nxp_c45_config_init()`, `nxp_c45_handle_interrupt()`, then the PTP worker path `nxp_c45_do_aux_work()`.
  - Interface-mode setup supports RGMII with programmable delays, RMII/MII/REVMII, SGMII, and internal mode.

## `sources/bpf-next/drivers/net/phy/nxp-c45-tja11xx.h`
- Purpose: Shared private definitions for the NXP C45 driver and optional MACsec implementation.
- Important symbols/config:
  - `struct nxp_c45_phy` is the cross-file private state carrier for PHY, PTP, SKB queues, GPIO/PTP config, MACsec pointer, and mode flags.
  - `VEND1_PORT_FUNC_ENABLES` is shared with both the main and MACsec files.
- Dependencies:
  - Includes `<linux/ptp_clock_kernel.h>` and relies on `struct nxp_c45_phy_data` being visible to users of the header.
  - Uses `IS_ENABLED(CONFIG_MACSEC)` to provide real prototypes or inline no-op stubs.
- Integration role:
  - This header is the boundary between the base PHY driver and the MACsec extension file.
- Risks:
  - `struct nxp_c45_phy` references `const struct nxp_c45_phy_data *phy_data`, but the main C file mostly fetches driver data directly instead of populating that field; it appears unused in the visible code.
- Study notes:
  - The conditional stub pattern keeps the base driver buildable without `CONFIG_MACSEC`.

## `sources/bpf-next/drivers/net/phy/nxp-cbtx.c`
- Purpose: Driver for the embedded 100BASE-TX PHY inside the NXP SJA1110 switch.
- Important symbols/config:
  - Registers cover MDIX mode, true powerdown, RX error counter, and IRQ control.
  - `CBTX_MODE_CTRL_STAT_AUTO_MDIX_EN` and `CBTX_MODE_CTRL_STAT_MDIX_MODE` implement the full MDI/MDIX policy.
- Dependencies:
  - Mostly generic phylib (`genphy_soft_reset`, `genphy_config_aneg`, `genphy_read_status`, suspend/resume).
- Integration role:
  - `cbtx_soft_reset()` first clears “true power down”, then delegates to generic reset.
  - `cbtx_config_aneg()` applies MDI/MDIX policy and then runs generic autoneg.
  - `cbtx_get_*` exposes one ethtool stat: `100btx_rx_err`.
- Risks:
  - Status/IRQ handling is simple and relies on hardware-specific IRQ enable-state masking done in software by reading both `CBTX_IRQ_STAT` and `CBTX_IRQ_ENABLE`.
- Study notes:
  - This is a compact example of a vendor PHY driver that adds just enough policy around generic 100BASE-TX behavior.

## `sources/bpf-next/drivers/net/phy/nxp-tja11xx.c`
- Purpose: Driver for earlier NXP TJA1100/TJA1101/TJA1102/TJA1102S BroadR-Reach / 100BASE-T1 PHYs, including dual-port TJA1102 quirks, hwmon alarms, cable test, and interrupt support.
- Important symbols/config:
  - `struct tja11xx_priv` holds the `phydev`, a deferred work item used to register TJA1102 port 1, and RMII flags.
  - Register model is Clause 22/vendor-specific (`MII_ECTRL`, `MII_CFG1`, `MII_INTSRC`, `MII_COMMCFG`, etc.).
  - DT property `nxp,rmii-refclk-in` influences RMII interface mode.
- Dependencies:
  - Uses generic phylib plus `hwmon`, `ethtool` cable-test netlink helpers, OF MDIO helpers, and kernel workqueues.
- Integration role:
  - `tja11xx_config_init()` enables register writes, fixes interface mode, wake/power state, sleep timeout, auto-op, and ACKs interrupts.
  - `tja11xx_config_aneg()` only adjusts master/slave selection and optionally runs a cable test before `__genphy_config_aneg()`.
  - TJA1102 port 0 schedules `tja1102_p1_register()` to synthesize/register port 1 as a second PHY device on the adjacent MDIO address.
  - hwmon exposes two alarms via `MII_INTSRC`: temperature and undervoltage.
- Risks:
  - Dual-port TJA1102 registration is deferred work that assumes port 1 is always `addr + 1`; the code explicitly says anything beyond two ports would need rework.
  - Alarm attribute naming in `tja11xx_hwmon_read()` is easy to mix up: `hwmon_in_lcrit_alarm` maps to `TEMP_ERR`, while `hwmon_temp_crit_alarm` maps to `UV_ERR`.
  - Cable-test support is polling-based and only active on certain variants.
- Study notes:
  - The TJA1102 port-splitting logic is the main nontrivial part; read `tja1102_p0_probe()`, `tja1102_p1_register()`, and `tja1102_match_phy_device()` together.
  - Compared with the newer C45 driver, this file is much more Clause 22/vendor-register oriented.

## `sources/bpf-next/drivers/net/phy/open_alliance_helpers.c`
- Purpose: Small helper library translating OPEN Alliance 1000BASE-T1 TDR diagnostic register values into ethtool-facing results.
- Important symbols/config:
  - `oa_1000bt1_get_ethtool_cable_result_code()` maps TDR status and “resolution not possible” distance to standardized ethtool cable result codes.
  - `oa_1000bt1_get_tdr_distance()` converts encoded distance to centimeters or `-ERANGE`.
- Dependencies:
  - Depends on bit definitions from `open_alliance_helpers.h` and ethtool netlink result enums.
- Integration role:
  - Exported GPL symbols intended for reuse by individual PHY drivers that implement the actual register access.
- Risks:
  - Only translates values; drivers must still know when their device’s TDR register is valid and what register offset contains it.
- Study notes:
  - This file is intentionally thin; the companion header carries most protocol meaning.

## `sources/bpf-next/drivers/net/phy/open_alliance_helpers.h`
- Purpose: Shared constants and prototypes for OPEN Alliance 1000BASE-T1 TDR helpers.
- Important symbols/config:
  - Defines activation/status/distance masks and enumerated status values for the HDD.TDR register.
  - `OA_1000BT1_HDD_TDR_DISTANCE_RESOLUTION_NOT_POSSIBLE` is the sentinel consumed by the C helpers.
- Dependencies:
  - Uses `GENMASK` in macros, so includers need the usual kernel bit helpers in scope indirectly.
- Integration role:
  - Acts as a device-agnostic semantic layer for drivers implementing OPEN Alliance cable diagnostics.
- Risks:
  - Comments describe distance units approximately in meters, while the C helper returns centimeters by multiplying by 100; consumers should follow the helper API, not the raw-field intuition.
- Study notes:
  - This header is reusable across vendors because it intentionally avoids binding to a specific register address.

## `sources/bpf-next/drivers/net/phy/phy-c45.c`
- Purpose: Core generic Clause 45 phylib implementation: abilities discovery, autonegotiation, forced-mode PMA setup, link reading, EEE, BASE-T1, OATC14 cable/PLCA/SQI helpers, loopback, fast retrain.
- Important symbols/config:
  - `genphy_c45_baset1_able()` caches `phydev->pma_extable` and steers many BASE-T1-specific paths.
  - `genphy_c45_pma_setup_forced()`, `genphy_c45_an_config_aneg()`, `genphy_c45_read_status()` are the central generic entry points drivers reuse.
  - OATC14 helpers add standard management support for 10BASE-T1S cable test, SQI/SQI+, and PLCA in MMD 31.
- Dependencies:
  - Includes `mdio-open-alliance.h` and `phylib-internal.h`.
  - Consumed by many vendor drivers in this manifest (`mxl-gpy`, `ncn26000`, `nxp-c45-tja11xx`).
- Integration role:
  - Provides exported helper symbols that vendor drivers plug directly into `struct phy_driver`.
  - Bridges ethtool link modes, Clause 45 standard registers, and phylib `phy_device` fields.
- Risks:
  - Behavior forks significantly for BASE-T1 vs classic copper PHYs; callers need to understand which path their device triggers.
  - Some helpers treat optional registers leniently (`genphy_c45_read_eee_abilities()` ignores unsupported-register errors); debugging missing EEE support requires remembering that.
  - `genphy_c45_pma_setup_forced()` assumes PMA/PMD type from requested speed and current abilities; unusual PHY media combinations may need vendor overrides.
- Study notes:
  - Best reading path: capabilities discovery, AN config/restart, status read, then optional blocks (EEE, OATC14, PLCA).
  - This file is the shared behavioral substrate that explains why many vendor drivers are small.

## `sources/bpf-next/drivers/net/phy/phy-caps.h`
- Purpose: Internal header for link capability conversions among ethtool linkmodes, abstract capability bits, interface types, and media groupings.
- Important symbols/config:
  - `enum` capability IDs (`LINK_CAPA_10HD` through `LINK_CAPA_1600000FD`) and `LINK_CAPA_ALL`.
  - `struct link_capabilities` ties a speed/duplex pair to an ethtool linkmode mask.
  - Declares lookup/conversion helpers such as `phy_caps_lookup()`, `phy_caps_from_interface()`, `phy_caps_medium_get_supported()`.
- Dependencies:
  - Internal-only header built on `<linux/ethtool.h>` and `<linux/phy.h>`.
- Integration role:
  - Supports phylib’s capability reasoning, max-speed filtering, interface-to-capability mapping, and media classification.
- Risks:
  - Header only; behavior is elsewhere. The enum ordering is ABI-relevant only inside phylib internals, so consumers must treat it as implementation detail.
- Study notes:
  - Useful as a map of the capability abstraction layer, especially when tracing how supported/advertised masks are constructed.
