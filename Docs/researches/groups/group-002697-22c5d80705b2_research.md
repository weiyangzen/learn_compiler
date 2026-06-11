## `sources/bpf-next/drivers/net/phy/microchip_rds_ptp.c`
- Purpose: implements PTP/PHC support for Microchip RDS PHYs, covering PHC time read/write/adjust, hardware timestamp enablement, TX/RX timestamp matching, periodic output, interrupt handling, and probe-time registration into the PHY timestamping path.
- Important symbols: `mchp_rds_phy_{read,write,modify,set_bits}_mmd()` centralize register access using `BASE_PORT/BASE_CLK` and `PTP_MMD`; `mchp_rds_ptp_ltc_*()` back the `ptp_clock_info` callbacks; `mchp_rds_ptp_{txtstamp,rxtstamp}` integrate with `struct mii_timestamper`; `mchp_rds_ptp_handle_interrupt()` drains RX/TX timestamp FIFOs and overflow conditions.
- Dependencies: relies on Linux PHY/PTP infrastructure (`phy_*_mmd`, `ptp_clock_register`, `ptp_classify_raw`, `ptp_parse_header`, `skb_*`, `netif_rx`, `skb_complete_tx_timestamp`) plus constants/structs from `microchip_rds_ptp.h`.
- Integration role: `mchp_rds_ptp_probe()` allocates `struct mchp_rds_ptp_clock`, registers a PHC, wires `phydev->mii_ts`, initializes queues/lists/locks, and configures default timestamping so the parent PHY driver can expose PHC + hardware timestamping.
- Risks: `mchp_get_pulsewidth()` never initializes `*pulse_width` if `on` exceeds the largest supported width; `mchp_rds_ptp_perout_off()` does not check read failure before mutating `general_config`; `mchp_rds_ptp_match_rx_skb()` removes `rx_ts_list` entry after releasing `rx_ts_lock`, which is a concurrency smell; several read helpers return `int` but some callers store into unsigned types before error checks.
- Study notes: the RX/TX matching model is sequence-ID based, with skbs and hardware timestamps arriving in either order; perout generation is done by programming a target time plus reload period, and adjtime refreshes the target when an event output is active.

## `sources/bpf-next/drivers/net/phy/microchip_rds_ptp.h`
- Purpose: register map, bit definitions, sizes, helper macros, and public data structures/API for the Microchip RDS PTP block.
- Important symbols: `MCHP_RDS_PTP_CMD_CTL*`, LTC read/write/adjust registers, parser/timestamp enable registers, FIFO/status bits, perout target/reload registers, `MCHP_RDS_PTP_1PPM_FORMAT`, `MCHP_RDS_PTP_MAX_ADJ`, `MCHP_RDS_PTP_BUFFER_TIME`, and `struct mchp_rds_ptp_clock`.
- Dependencies: pulls in kernel PTP, net timestamping, MII, and PHY headers; conditionally exposes real or stubbed probe/interrupt APIs under `CONFIG_MICROCHIP_PHY_RDS_PTP`.
- Integration role: shared contract between `microchip_rds_ptp.c` and parent PHY drivers such as `microchip_t1.c`; `struct mchp_rds_ptp_clock` embeds both `ptp_clock_info` and `mii_timestamper`, so it is the bridge between PHC and PHY timestamping interfaces.
- Risks: `MCHP_RDS_PTP_GEN_CFG_LTC_EVT_MASK` targets bits 11:8 while `MCHP_RDS_PTP_GEN_CFG_LTC_EVT_SET(value)` shifts by 4, so mask/set macros are internally inconsistent in visible code; the header exposes many raw register constants with minimal semantic grouping, so misuse is easy.
- Study notes: `port_base_addr`, `clk_base_addr`, and `mmd` are the addressing parameters that let the same logic target different PHY instances/blocks.

## `sources/bpf-next/drivers/net/phy/microchip_t1.c`
- Purpose: PHY driver for Microchip LAN87xx/LAN937x/LAN887x T1 parts, covering init sequences, interface mode setup, forced master/slave handling, interrupts, SQI, cable diagnostics, stats, and LAN887x PTP integration.
- Important symbols: `access_ereg()` and `access_ereg_modify_changed()` abstract vendor “external register” banks; large `access_ereg_val`/`lan887x_regwr_map` tables encode silicon bring-up sequences; `lan887x_priv` stores cumulative stats and the optional `mchp_rds_ptp_clock`.
- Dependencies: uses generic phylib helpers (`genphy_*`, `phy_*_mmd`, `phy_read_poll_timeout`, ethtool cable-test helpers) and the Microchip RDS PTP layer via `mchp_rds_ptp_probe()`, `mchp_rds_ptp_top_config_intr()`, and `mchp_rds_ptp_handle_interrupt()`.
- Integration role: registers three `struct phy_driver` instances. LAN87xx/LAN937x use Clause 22 plus vendor bank access; LAN887x is Clause 45-heavy, exposes stats, supports RGMII/SGMII SKU gating, and conditionally enables PTP when interrupts are available.
- Risks: `lan87xx_cable_test_report()` uses `pos_peak_in_phases_hybrid` in decision logic but never assigns it, making the fault-detection checks suspect; many init/cable-test flows are raw magic-value scripts from app notes, so maintenance depends on exact silicon revisions; in `lan887x_phy_init()` the pin-mux enable `phy_modify_mmd()` return value is ignored.
- Study notes: LAN887x speed changes are intentionally disruptive and require both chip and PHY soft resets; cable diagnostics hard-reset the PHY in and out of test mode, then rebuild normal configuration.

## `sources/bpf-next/drivers/net/phy/microchip_t1s.c`
- Purpose: PHY driver for Microchip 10BASE-T1S devices (LAN867x/LAN865x), mostly applying revision-specific configuration fixups, PLCA control, and a few special bus-access rules for OA-TC6/internal PHY variants.
- Important symbols: revision-specific fixup arrays such as `lan867x_revb1_fixup_*`, `lan865x_revb_fixup_*`, and `lan867x_revd0_fixup_*`; indirect config access helpers for LAN865x (`lan865x_revb_indirect_read`, offset generation, cfgparam writers); `lan86xx_plca_set_cfg()` toggles collision detection around PLCA mode.
- Dependencies: built on generic Clause 45 phylib helpers (`genphy_c45_plca_*`, `genphy_c45_oatc14_*`, `phy_{read,write,modify}_mmd`) and, for LAN865x internal PHY, direct `__mdiobus_c45_{read,write}` to bypass the normal Clause-22-indirect path.
- Integration role: exposes one driver per exact PHY revision, with different `config_init` entry points and selective overrides for PLCA, cable test, SQI, and MMD access. The file is primarily a hardware-fixup layer rather than a rich runtime driver.
- Risks: behavior is tightly coupled to app-note tables and revision IDs, so new revisions likely require new tables rather than graceful fallback; several helpers read existing cfg params but overwrite with computed values, implying “read” is mostly validation/context; direct C45 bus calls for LAN865x assume the Open Alliance transport can service them correctly.
- Study notes: Rev.D0 has explicit “link active selection” because CSMA/CD mode lacks autonegotiation; PLCA enablement also disables collision detection per app-note guidance.

## `sources/bpf-next/drivers/net/phy/mii_timestamper.c`
- Purpose: shared registry for external MII timestamping controllers and per-port `struct mii_timestamper` acquisition/release.
- Important symbols: global `mii_timestamping_devices` list protected by `tstamping_devices_lock`; `register_mii_tstamp_controller()`/`unregister_mii_tstamp_controller()` manage controller lifetime; `register_mii_timestamper()` looks up a controller by OF node and probes a specific channel.
- Dependencies: only depends on the generic MII timestamping API (`struct mii_timestamping_ctrl`, `struct mii_timestamper`) plus core device model lifetime helpers (`get_device`, `put_device`).
- Integration role: decouples MAC/PHY consumers from the actual timestamping controller implementation. Controllers register once; PHY/MAC code later resolves the controller by device tree node and port number.
- Risks: `list_add_tail(&mii_timestamping_devices, &desc->list)` has the arguments reversed versus normal kernel list API usage, which would corrupt the list if this is not a local macro variant; `register_mii_timestamper()` returns `-EPROBE_DEFER` whenever no controller matches, so call sites must distinguish “not present yet” from other failures.
- Study notes: statically embedded PHY `mii_timestamper`s are intentionally excluded from `unregister_mii_timestamper()` by checking `mii_ts->device`.

## `sources/bpf-next/drivers/net/phy/motorcomm.c`
- Purpose: large multi-chip Motorcomm PHY driver covering YT8511, YT8521, YT8531, YT8531S, and YT8821 with support for extended-register access, combo UTP/fiber arbitration, RGMII delay tuning, WOL, LED hardware control, and YT8821 2.5G setup.
- Important symbols: `ytphy_{read,write,modify}_ext*()` implement extended-register paging; `struct yt8521_priv` tracks combo-mode media state; `ytphy_rgmii_delays[]` maps DT ps values to register encodings; `yt8521_*` functions handle dual UTP/fiber register spaces; `yt8821_*` functions configure serdes/UTP analog tuning and rate-matching behavior.
- Dependencies: heavily uses phylib core helpers, OF/DT properties, ethtool WOL/LED APIs, and page-selection primitives. Combo-mode handling relies on careful MDIO bus locking and explicit page switching.
- Integration role: registers one `phy_driver` per chip family. YT8521/YT8531S are dual-space combo devices, YT8531 is simpler RGMII copper, and YT8821 adds 2.5G-specific serdes/analog init and interface switching between SGMII and 2500BASE-X.
- Risks: page arbitration and stateful `priv->reg_page` handling are easy to break and are spread across config/read/aneg paths; `yt8521_adjust_status()` returns errors but callers ignore them, so LPA/pause read failures can be silently lost; many chip behaviors are DT-driven, so incorrect properties directly alter clock inversion, delays, drive strength, or sync clock output.
- Study notes: the combo PHY logic treats UTP as higher-priority during arbitration, then latches the winning media into `priv->reg_page`; YT8821 dynamically updates `phydev->interface` based on negotiated speed in auto BX2500/SGMII mode.

## `sources/bpf-next/drivers/net/phy/mscc/Makefile`
- Purpose: build composition for the MSCC/Microsemi PHY driver objects.
- Important symbols/configuration: `obj-$(CONFIG_MICROSEMI_PHY) := mscc.o`; always links `mscc_main.o` and `mscc_serdes.o`; conditionally adds `mscc_macsec.o` under `CONFIG_MACSEC` and `mscc_ptp.o` under `CONFIG_NETWORK_PHY_TIMESTAMPING`.
- Dependencies: build-time dependency wiring only; feature slices are gated by Kconfig rather than runtime stubs here.
- Integration role: shows the MSCC driver is split into core, serdes, optional MACsec, and optional PTP objects, matching the conditional declarations in `mscc.h`.
- Risks: feature presence changes the object list, so headers must keep stubbed APIs consistent with these Kconfig combinations.
- Study notes: useful as an index for where timestamping and MACsec logic live even though those source files are not part of this work item.

## `sources/bpf-next/drivers/net/phy/mscc/mscc.h`
- Purpose: central hardware-definition header for Microsemi/MSCC VSC85xx PHYs, including register/page constants, firmware names, shared private structs, and cross-object function prototypes.
- Important symbols: page selectors like `MSCC_PHY_PAGE_*`; register/bit definitions for MAC interface selection, interrupt masks, WOL, GPIO/microcontroller patch RAM, CSR/MCB access, and token-ring/test pages; `struct vsc8531_private` holds LED, MACsec, timestamping, queue, and locking state.
- Dependencies: conditionally includes `mscc_macsec.h`; conditionally exposes real or stub timestamping/MACsec function prototypes based on `CONFIG_MACSEC` and `CONFIG_NETWORK_PHY_TIMESTAMPING`.
- Integration role: acts as the ABI-like contract among `mscc_main.o`, `mscc_serdes.o`, optional MACsec/PTP objects, and any shared register block headers. The `vsc8531_private` layout is especially important because it spans multiple optional subsystems.
- Risks: this header centralizes many unrelated hardware blocks and compile-time feature paths, so structure/layout changes have broad blast radius; raw numeric register definitions and page conventions are easy to misuse without the matching implementation context.
- Study notes: the timestamping-related fields in `struct vsc8531_private` show that MSCC PHY timestamping is per-PHY but partly shared across paired PHYs and common GPIO state.

## `sources/bpf-next/drivers/net/phy/mscc/mscc_fc_buffer.h`
- Purpose: register and bitfield definitions for the MSCC flow-control buffer block.
- Important symbols: config register offsets `MSCC_FCBUF_*`, enable bits for TX/RX, pause generation/reaction controls, PPM rate-adaptation thresholds, queue start/end encodings, and XON/XOFF threshold macros.
- Dependencies: standalone register-map header using `BIT()`/`GENMASK()` conventions; meant to be consumed by MSCC implementation files.
- Integration role: abstracts the FC-buffer programming interface so implementation code can express queue sizing and pause-rate behavior symbolically instead of with raw constants.
- Risks: pure macro layer with no validation or typing; incorrect field composition will compile cleanly and only fail in hardware behavior.
- Study notes: the block appears to manage both buffering and pause/PPM adaptation, so it likely sits between line-side MAC timing and PHY-side clock tolerance logic.

## `sources/bpf-next/drivers/net/phy/mscc/mscc_mac.h`
- Purpose: register and bitfield definitions for an MSCC line-side MAC block and related 1588 protocol-mode control.
- Important symbols: `MSCC_MAC_CFG_*` offsets for enable, mode, max length, tagging, loopback, packet formatting, pause handling, sticky status, and 32/40-bit statistics counters; field macros for pause values, preamble/IPG handling, padding/FCS/preamble insertion, and `MSCC_PROC_IP_1588_TOP_CFG_STAT_MODE_CTL_*`.
- Dependencies: another standalone register-map header intended for the MSCC implementation files; relies on standard kernel bit macros.
- Integration role: provides the symbolic layout for configuring MAC behavior and reading MAC statistics, and exposes one visible tie-in to the 1588 top-level protocol mode.
- Risks: like `mscc_fc_buffer.h`, this is low-level hardware ABI material with no guardrails; several counters are split across LSB/MSB registers, so callers must sequence reads correctly in implementation code.
- Study notes: the presence of padding/FCS/preamble control and pause-state registers indicates the line MAC can be tuned for frame adaptation around PHY/MACsec/PTP pipelines.
