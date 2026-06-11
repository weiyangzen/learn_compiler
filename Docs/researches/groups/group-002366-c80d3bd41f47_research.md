## `sources/bpf-next/drivers/net/dsa/lan9303-core.c`
- Purpose: core DSA driver logic for LAN9303/LAN9354-class 3-port switches. It owns reset/probe, regmap access helpers, PHY access abstraction, ALR/FDB management, port state programming, phylink hooks, and DSA switch registration.
- Important symbols:
  - Large register map and bit definitions for system, PMI/MDIO indirection, switch CSR indirection, ALR, VLAN, mirroring, MIB/RMON-like counters.
  - `lan9303_read()` retries I2C arbitration-loss-like `-EAGAIN`; `lan9303_read_wait()` polls busy bits.
  - `lan9303_indirect_phy_ops` exports indirect PHY access over switch PMI registers.
  - ALR cache helpers (`lan9303_alr_cache_find_*`, `lan9303_alr_add_port`, `lan9303_alr_del_port`) maintain software shadowing of static FDB/multicast entries.
  - DSA ops cover setup, stats, bridge/STP/FDB/MDB, VLAN tag protocol, port enable/disable, and phylink capabilities.
- Dependencies/integration:
  - Depends on `struct lan9303`/`struct lan9303_phy_ops` from `<linux/dsa/lan9303.h>`, DSA/phylink APIs, regmap, GPIO reset, VLAN helper calls, and transport-specific `chip->ops`.
  - Exported entry points `lan9303_probe/remove/shutdown` are consumed by I2C and MDIO front-ends.
  - Port 0 is hard-coded as CPU/xMII port; user ports are 1 and 2.
- Risks:
  - Many helper paths ignore intermediate return values (`lan9303_alr_make_entry_raw`, ALR loops, some bridge/tagging writes), so hardware programming failures can be silent.
  - ALR cache is software-maintained and only tracks static entries added through this driver; divergence from hardware is possible if firmware/EEPROM programs entries externally.
  - `lan9303_csr_reg_wait()` discards read errors while polling.
  - Device acceptance check only admits chip IDs `0x9303` and `0x9354` despite more IDs being defined.
- Study notes:
  - The driver implements “separated ports” by mirroring 1/2 toward 0 and blocking direct 1<->2 forwarding, then switches to normal bridge mode when both user ports join the same bridge.
  - Tagging is special-tag/VLAN-like, not generic 802.1Q switching; CPU-facing port behavior is central to understanding data flow.
  - Probe sequence is sensitive to EEPROM boot timing and reset GPIO presence.

## `sources/bpf-next/drivers/net/dsa/lan9303.h`
- Purpose: thin internal header exposing shared LAN9303 core interfaces to transport drivers.
- Important symbols:
  - Declares `lan9303_register_set` regmap access table.
  - Declares `lan9303_indirect_phy_ops`.
  - Declares lifecycle hooks `lan9303_probe/remove/shutdown`.
- Dependencies/integration:
  - Includes `<linux/dsa/lan9303.h>`, which is where the shared `struct lan9303` and PHY op types come from.
  - Used by `lan9303_i2c.c` and `lan9303_mdio.c`.
- Risks:
  - Almost all real structure definitions live outside this file; understanding callers requires the public Linux header too.
- Study notes:
  - This is intentionally minimal: transport drivers supply a `regmap`, `dev`, and PHY ops, then delegate everything else to core.

## `sources/bpf-next/drivers/net/dsa/lan9303_i2c.c`
- Purpose: I2C transport binding for the LAN9303 core driver.
- Important symbols:
  - `struct lan9303_i2c` wraps `i2c_client` plus embedded `struct lan9303`.
  - `lan9303_i2c_regmap_config` defines 8-bit register addresses, 32-bit values, no cache, and uses `lan9303_register_set` for access control.
  - OF match: `"smsc,lan9303-i2c"`.
- Dependencies/integration:
  - Uses `devm_regmap_init_i2c()` and the core’s exported `lan9303_indirect_phy_ops`.
  - `probe` sets `chip.dev`, `chip.regmap`, `chip.ops`, then calls `lan9303_probe()`.
  - `remove` and `shutdown` delegate to core.
- Risks:
  - No transport-specific recovery beyond what the core does for early I2C arbitration loss.
  - Shutdown clears clientdata only after `lan9303_shutdown()`, which is fine but means stale state persists until then.
- Study notes:
  - This file is purely plumbing; nearly all behavioral logic is in `lan9303-core.c`.

## `sources/bpf-next/drivers/net/dsa/lan9303_mdio.c`
- Purpose: MDIO-managed transport binding for LAN9303/LAN9354.
- Important symbols:
  - `PHY_ADDR()` / `PHY_REG()` translate byte-addressed switch registers into 16-bit MDIO transactions.
  - Custom regmap callbacks `lan9303_mdio_read/write()` split/join 32-bit switch registers across two MDIO reads/writes under `mdio_lock`.
  - `lan9303_mdio_phy_ops` provides direct nested MDIO access for external/internal PHYs.
  - OF matches include `"smsc,lan9303-mdio"` and `"microchip,lan9354-mdio"`.
- Dependencies/integration:
  - Uses generic `devm_regmap_init()` with function-backed regmap instead of MMIO/I2C helpers.
  - Delegates common lifecycle to `lan9303_probe/remove/shutdown`.
- Risks:
  - Read/write helpers assume split 16-bit accesses are always coherent; there is no retry/verification around paired transfers.
  - No device ID table, only OF matching.
- Study notes:
  - MDIO-managed mode avoids the core’s indirect PMI PHY path by supplying bus-native PHY read/write callbacks.

## `sources/bpf-next/drivers/net/dsa/lantiq/Kconfig`
- Purpose: build-time option definitions for Lantiq/Intel/MaxLinear DSA drivers.
- Important symbols/config:
  - `NET_DSA_LANTIQ_COMMON` is a hidden tristate library target selecting `REGMAP`.
  - `NET_DSA_LANTIQ_GSWIP` enables SoC-integrated GSWIP 2.1 family support and selects `NET_DSA_TAG_GSWIP`.
  - `NET_DSA_MXL_GSW1XX` enables standalone MaxLinear GSW1xx family and selects `NET_DSA_TAG_MXL_GSW1XX` plus `PHY_COMMON_PROPS`.
- Dependencies/integration:
  - Controls objects built in the sibling Makefile.
  - Help text documents supported hardware families and port layouts.
- Risks:
  - `NET_DSA_LANTIQ_COMMON` being hidden means it is only user-visible through dependents; debugging config resolution requires following selects.
- Study notes:
  - The common library is shared by both SoC GSWIP and standalone GSW1xx despite different transports.

## `sources/bpf-next/drivers/net/dsa/lantiq/Makefile`
- Purpose: object composition for Lantiq/MaxLinear DSA drivers.
- Important symbols/config:
  - `lantiq_gswip.o` built for `CONFIG_NET_DSA_LANTIQ_GSWIP`.
  - `lantiq_gswip_common.o` built for `CONFIG_NET_DSA_LANTIQ_COMMON`.
  - `mxl-gsw1xx.o` built for `CONFIG_NET_DSA_MXL_GSW1XX`.
- Dependencies/integration:
  - Encodes the split between front-end drivers and shared common logic.
- Risks:
  - None in code path terms; this is straightforward build wiring.
- Study notes:
  - Useful map for finding which runtime code is shared versus family-specific.

## `sources/bpf-next/drivers/net/dsa/lantiq/lantiq_gswip.c`
- Purpose: platform/MMIO front-end for Lantiq/Intel xRX200/xRX300/xRX330 GSWIP switches, plus GPHY firmware loading.
- Important symbols:
  - SoC-specific phylink capability providers `gswip_xrx200_phylink_get_caps()` and `gswip_xrx300_phylink_get_caps()`.
  - `xway_gphy_match_data` tables choose FE/GE firmware names based on compatible and GSWIP version.
  - `gswip_gphy_fw_*` functions manage reset, firmware request, DMA-coherent placement, RCU register programming, and post-reset delays.
  - `gswip_probe()` maps three MMIO regions (`switch`, `mdio`, `mii`), validates hardware version against DT compatible, optionally loads GPHY firmware, then calls `gswip_probe_common()`.
- Dependencies/integration:
  - Uses `lantiq_gswip.h` register definitions, `lantiq_pce.h` microcode reference, syscon/regmap for RCU, reset/clock frameworks, DSA registration via common code.
  - HW personality is selected via `of_device_get_match_data()` returning `struct gswip_hw_info`.
- Risks:
  - Firmware load path has multiple timing assumptions (`200 ms`, `300 ms`) derived from vendor behavior; fragile on marginal systems.
  - Several writes in firmware load/remove path are unchecked or return early without undoing already-enabled resources.
  - Version/compatible validation is strict; DT mismatch causes probe refusal even if hardware is otherwise reachable.
- Study notes:
  - This file is transport/platform and GPHY-management heavy; switching behavior itself mostly lives in `lantiq_gswip_common.c`.

## `sources/bpf-next/drivers/net/dsa/lantiq/lantiq_gswip.h`
- Purpose: primary register and type definition header for GSWIP common/front-end drivers.
- Important symbols:
  - Extensive register/bitfield definitions for MDIO controller, MII blocks, core switch, PCE tables, MAC control, DMA port control.
  - `GSWIP_VERSION_GE()` compensates for hardware’s reversed major/minor byte ordering.
  - `GSWIP_MAX_PACKET_LENGTH` documents a practical RX limit of 2400 bytes due to observed lockups/drops.
  - Core structs: `gswip_pce_microcode`, `gswip_hw_info`, `gswip_gphy_fw`, `gswip_vlan`, `gswip_priv`.
- Dependencies/integration:
  - Shared by `lantiq_gswip.c`, `lantiq_gswip_common.c`, and MaxLinear GSW1xx files.
  - `gswip_hw_info` is the abstraction point for hardware-family differences: max ports, allowed CPU ports, MII register presence, PCE microcode, phylink/PCS hooks.
- Risks:
  - Many register defines encode hardware quirks directly; misuse across families is easy without respecting `hw_info`.
  - The MTU comment is operationally গুরুত্বপূর্ণ: software may advertise a higher theoretical capability than this header endorses as safe.
- Study notes:
  - Read this before the common driver; it explains why the common code branches on `hw_info` rather than separate subclasses.

## `sources/bpf-next/drivers/net/dsa/lantiq/lantiq_gswip_common.c`
- Purpose: shared DSA implementation for GSWIP-like switches, covering setup, VLAN/FID modeling, FDB/MDB/STP, MDIO controller, phylink, stats, MTU, and switch registration.
- Important symbols:
  - `struct gswip_pce_table_entry` models the PCE table access ABI.
  - `gswip_pce_table_entry_read/write()` serialize PCE table access under `pce_table_lock`.
  - `gswip_add_single_port_br()` creates per-port standalone “bridges” in hardware to stop default LAN-to-LAN forwarding.
  - VLAN model: `gswip_vlan_active_create/remove`, `gswip_vlan_add/remove`, `gswip_port_commit_pvid()`.
  - FDB model: `gswip_port_fdb*()` programs `GSWIP_TABLE_MAC_BRIDGE`, with version-specific valid/static bit semantics.
  - `gswip_setup()` performs reset, disables DMA on all ports, loads parser microcode, enables VLAN-aware switching, flushes MAC table, and registers an MDIO bus.
- Dependencies/integration:
  - Consumes `gswip_hw_info` from the front-end for port topology, phylink caps, tag protocol, microcode, optional PCS hooks, and optional port setup.
  - Uses DSA bridge/VLAN/FDB APIs, phylink MAC ops, and regmap-backed switch/MMIO access.
- Risks:
  - Hardware bridge/VLAN model is materially different from Linux DSA; correctness depends on careful FID/VLAN slot bookkeeping in `priv->vlans[64]`.
  - `gswip_probe_common()` registers the DSA switch before validating CPU-port topology; failure path unregisters, but probe ordering is a little unusual.
  - PCE/BM table operations are synchronous and polled; timeout handling is present but many intermediate regmap writes are unchecked.
  - `gswip_port_fdb()` ignores `vid` directly and keys by bridge FID; this is intentional for this hardware model but easy to misread.
- Study notes:
  - This is the key behavioral file for both SoC GSWIP and GSW1xx.
  - The per-port standalone bridge trick is central to understanding why unbridged ports do not leak traffic.
  - Stats come from BM RAM rather than direct MAC registers.

## `sources/bpf-next/drivers/net/dsa/lantiq/lantiq_pce.h`
- Purpose: embedded parser/PCE microcode image for classic GSWIP hardware.
- Important symbols:
  - Output field enum (`OUT_*`), parser length types (`INSTR`, `IPV6`, `LENACCU`), flag enum (`FLAG_*`), and `MC_ENTRY` packing macro.
  - `gswip_pce_microcode[]` is a static firmware-like instruction table describing Ethernet/VLAN/PPPoE/IPv4/IPv6/IGMP parsing.
- Dependencies/integration:
  - Consumed by `lantiq_gswip.c` through `gswip_hw_info.pce_microcode`, then loaded by `gswip_pce_load_microcode()` in common code.
- Risks:
  - This is effectively hardware microcode encoded as C constants; accidental edits are high-risk and hard to review without datasheet context.
- Study notes:
  - Treat this as data, not normal logic. The main thing to learn is that parser behavior is software-loaded, not fixed in silicon.

## `sources/bpf-next/drivers/net/dsa/lantiq/mxl-gsw1xx.c`
- Purpose: MDIO/SMDIO front-end and SerDes PCS implementation for standalone MaxLinear GSW1xx switches.
- Important symbols:
  - `struct gsw1xx_priv` embeds `struct gswip_priv` and adds SMDIO paging state, extra regmaps (`sgmii`, `gpio`, `clk`, `shell`), a phylink PCS, delayed work, and TBI mode tracking.
  - `gsw1xx_config_smdio_badr()` pages the switch’s SMDIO base address window.
  - Custom regmap bus wraps SMDIO MDIO transactions with nested `mdio_lock`.
  - PCS ops implement enable/disable, state read, reset, configuration for SGMII/1000Base-X/2500Base-X, AN restart workaround, and forced link-up.
  - Hardware data tables (`gsw12x_data`, `gsw140_data`, `gsw141_data`, `gsw150_data`) adapt the common GSWIP layer to different standalone products.
- Dependencies/integration:
  - Reuses `gswip_probe_common()` and the shared GSWIP DSA logic.
  - Uses `mxl-gsw1xx.h` and `mxl-gsw1xx_pce.h` for standalone-register definitions and updated parser microcode.
  - DT match chooses `gswip_hw_info`; probe validates shell manufacturer/part IDs before common registration.
- Risks:
  - PCS reset/configuration is delicate: shell reset, PHY polarity, NCO clock selection, and delayed `RANEG` clearing all encode hardware errata/workarounds.
  - `gsw1xx_rmii_slew_rate()` multiplies a bitmask by `rate`; valid only because accepted values are `0/1`.
  - Multiple regmaps over a paged MDIO transport increase risk of stale `smdio_badr` assumptions if low-level access patterns change.
- Study notes:
  - This file shows how far the shared GSWIP abstraction can stretch: same DSA core behavior, but totally different transport and optional PCS block.
  - The SGMII PCS path is the most ABI-sensitive logic here.

## `sources/bpf-next/drivers/net/dsa/lantiq/mxl-gsw1xx.h`
- Purpose: standalone GSW1xx register definition header.
- Important symbols:
  - Port-count and special-port constants (`GSW1XX_MII_PORT`, `GSW1XX_SGMII_PORT`).
  - SGMII PCS/TBI/PHY register definitions, GPIO mux registers, shell ID/reset fields, RGMII slew control, and clock/NCO settings.
  - `GSW1XX_SMDIO_BADR_UNKNOWN` and base addresses for the different internal register windows.
- Dependencies/integration:
  - Consumed only by `mxl-gsw1xx.c` in this subset.
- Risks:
  - Many defines are shell/PCS-specific and separate from the generic GSWIP register space; mixing the two address domains would be easy to do incorrectly.
- Study notes:
  - Use this alongside the PCS code; most “magic numbers” in `mxl-gsw1xx.c` resolve here.

## `sources/bpf-next/drivers/net/dsa/lantiq/mxl-gsw1xx_pce.h`
- Purpose: updated PCE/parser microcode table for MaxLinear GSW1xx.
- Important symbols:
  - Adds `FLAG_SVLAN` and `OUT_STAG0/1` handling versus older GSWIP microcode.
  - `gsw1xx_pce_microcode[]` is labeled as a V22_2X update with IPv6 fixes.
- Dependencies/integration:
  - Referenced by GSW1xx hardware descriptors in `mxl-gsw1xx.c`; loaded through shared `gswip_pce_load_microcode()`.
- Risks:
  - Same as `lantiq_pce.h`: data-only but semantically very dense and hardware-coupled.
- Study notes:
  - Comparing this file to `lantiq_pce.h` highlights parser evolution: stacked VLAN awareness and IPv6 parsing fixes are the main visible differences.

## `sources/bpf-next/drivers/net/dsa/microchip/Kconfig`
- Purpose: build-time configuration for Microchip KSZ/LAN937x DSA drivers.
- Important symbols/config:
  - `NET_DSA_MICROCHIP_KSZ_COMMON` is the umbrella driver/library option and selects taggers plus helpers (`NET_IEEE8021Q_HELPERS`, `DCB`, `PCS_XPCS`).
  - Transport-specific options: I2C, SPI, and KSZ8863 SMI.
  - Optional `NET_DSA_MICROCHIP_KSZ_PTP` gates timestamp/PTP support for newer families.
- Dependencies/integration:
  - Drives object selection in `microchip/Makefile`.
  - Help text clearly scopes KSZ8 vs KSZ9/LAN937x families.
- Risks:
  - The common option is user-facing and broad; multiple disjoint transports and chip families hang off it.
- Study notes:
  - KSZ8863 SMI is intentionally split from I2C/SPI because its management interface is MDIO-like, not generic SPI/I2C.

## `sources/bpf-next/drivers/net/dsa/microchip/Makefile`
- Purpose: build wiring for the Microchip DSA switch family.
- Important symbols/config:
  - Aggregates `ksz_common.o`, `ksz_dcb.o`, `ksz9477*`, `ksz8.o`, `lan937x_main.o` into `ksz_switch.o`.
  - Adds `ksz_ptp.o` only when `CONFIG_NET_DSA_MICROCHIP_KSZ_PTP` is enabled.
  - Transport modules: `ksz9477_i2c.o`, `ksz_spi.o`, `ksz8863_smi.o`.
- Dependencies/integration:
  - Shows that `ksz8.c` is one family implementation inside a larger common switch module.
- Risks:
  - None beyond understanding symbol provenance.
- Study notes:
  - Useful for locating which family-specific source participates in the monolithic `ksz_switch` object.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz8.c`
- Purpose: KSZ8-family DSA implementation covering reset, VLAN/FDB/MDB/MIB handling, MIIM-over-SMI emulation, CPU-port setup, MTU handling, mirroring, and phylink MAC adjustments.
- Important symbols:
  - Low-level helpers `ksz_cfg`, `ksz_port_cfg`, indirect accessors `ksz8_ind_read8/write8`, table accessors `ksz8_r_table/w_table`.
  - Per-family MTU paths `ksz8863_change_mtu()` vs `ksz8795_change_mtu()`.
  - MIB readers `ksz8_r_mib_cnt()` and `ksz8_r_mib_pkt()` with family-specific counter formats.
  - Dynamic/static MAC table functions, including `ksz8_r_dyn_mac_table()` and `ksz8_r_sta_mac_table()/w_sta_mac_table()`.
  - PHY emulation/translation layer: `ksz8_r_phy()/w_phy()` map Linux MIIM registers onto switch-private SMI register layouts.
  - VLAN helpers `ksz8_port_vlan_filtering/add/del()` and CPU-port bootstrap `ksz8_config_cpu_port()`.
- Dependencies/integration:
  - Relies heavily on chip metadata and ops exposed by unseen `ksz_common.h`/`ksz_device`/`dev->info`.
  - Called by transport drivers and common KSZ scaffolding; this file is the KSZ8-family behavior provider.
  - Uses DSA APIs for FDB dump callbacks, port iteration, CPU-port queries, and phylink port conversion.
- Risks:
  - Many family branches (`ksz88x3`, `ksz8463`, `ksz87xx`, `ksz8895 family`) change register semantics; accidental cross-family reuse is risky.
  - Some operations assume very small tables and linear scans, especially static MAC handling.
  - VLAN `remove_tag` policy allows only one tagging mode per port at a time; the code rejects mixed tagged/untagged membership changes unless no other VLANs exist.
  - Several helper paths ignore return values on intermediate register accesses, especially older-style code.
- Study notes:
  - This file mixes pure hardware programming with Linux-API translation logic; the PHY register emulation section is especially important for phylib behavior.
  - The comments around flow control and BMCR translation are valuable because the hardware bit mappings are irregular and family-specific.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz8.h`
- Purpose: internal interface header for the KSZ8 family implementation.
- Important symbols:
  - Declares setup/reset/init/exit hooks, PHY accessors, VLAN/FDB/MDB operations, MIB readers, mirror helpers, CPU-port config, PME helpers, phylink MAC link-up hook, and family-specific port-address helpers.
- Dependencies/integration:
  - Used by `ksz8863_smi.c` and presumably shared KSZ common code.
  - Exposes two addressing styles: generic KSZ8 and KSZ8463-specific.
- Risks:
  - This header is broad; most family functionality is exposed as free functions rather than a narrower ops table.
- Study notes:
  - Good index into `ksz8.c` responsibilities.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz8863_smi.c`
- Purpose: transport driver for KSZ8863/KSZ8873 over Microchip SMI, implemented as MDIO-framed register access.
- Important symbols:
  - Custom regmap read/write callbacks synthesize SMI frames using raw `__mdiobus_read/write()` under nested `mdio_lock`.
  - Three regmap configurations (`8/16/32-bit`) share the same transport but differ in value formatting/endian.
  - OF matches `"microchip,ksz8863"` and `"microchip,ksz8873"`.
- Dependencies/integration:
  - Uses `ksz_switch_alloc()` and `ksz_switch_register()` from the shared Microchip layer, and injects chip-specific regmap access tables from `device_get_match_data()`.
  - Stores the resulting `ksz_device` in `dev_set_drvdata()`.
- Risks:
  - The write callback treats the payload buffer as `u32 reg` followed by bytes; correctness depends on regmap’s packed buffer layout matching this expectation.
  - Uses raw `__mdiobus_*` calls, so locking discipline must stay correct.
- Study notes:
  - This file is transport glue only; chip behavior is in `ksz8.c` plus shared KSZ common code.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz8_reg.h`
- Purpose: central register/bitfield definition header for KSZ8xxx devices, with KSZ8795 as the baseline plus family-specific extensions.
- Important symbols:
  - Global and per-port control/status registers, MIB table constants, indirect-table selectors, VLAN/MAC table masks, PHY emulation register IDs, rate limiting, mirror, PME, ACL, and KSZ8463-specific registers.
  - Common aliases at the end (`P_BCAST_STORM_CTRL`, `S_FLUSH_TABLE_CTRL`, etc.) normalize family code in `ksz8.c`.
  - Counter size/overflow constants and static/dynamic table limits (`FID_ENTRIES`, `KSZ8_DYN_MAC_ENTRIES`).
- Dependencies/integration:
  - Heavily used by `ksz8.c`.
- Risks:
  - Some macros intentionally describe mismatched read/write layouts or family differences; reading the raw names without file comments can be misleading.
  - There is at least one suspicious self-referential-looking macro: `TABLE_LINK_MD` uses `TABLE_LINK_MD` in its own definition spelling, so this area deserves extra scrutiny when editing.
- Study notes:
  - This header is the hardware map for KSZ8 work; pair it with `ksz8.c` comments when interpreting translated MIIM behavior.
