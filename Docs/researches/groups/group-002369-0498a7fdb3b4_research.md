## `sources/bpf-next/drivers/net/dsa/microchip/lan937x_main.c`
- Purpose: core LAN937x DSA switch logic for Microchip variants LAN9370/71/72/73/74. It handles PHY address mapping, indirect internal PHY access, switch reset/setup, CPU-port setup, MTU/ageing configuration, and RGMII delay tuning.
- Important symbols: variant-specific `lan937{0..4}_phy_addr[]` tables; `lan937x_create_phy_addr_map()` derives internal PHY addresses from chip ID plus strap-controlled offset; `lan937x_mdio_bus_preinit()` selects SPI-indirect vs side-MDIO PHY access; `lan937x_internal_phy_{read,write}()` perform VPHY indirect register cycles via `REG_VPHY_IND_*`; `lan937x_setup()` applies global MAC/backoff/MIB/clock/VPHY configuration.
- Dependencies: Linux DSA/phylink helpers, regmap-backed `ksz_*` accessors from `ksz_common.h` / `ksz9477.h`, and register definitions from `lan937x_reg.h`. It relies heavily on fields inside `struct ksz_device` and `dev->info`.
- Integration role: variant-generic implementation layer under the LAN937x family, exporting helpers used by the broader KSZ/Microchip DSA stack for setup, PHY access, phylink capability reporting, CPU port bring-up, and traffic control (`lan937x_tc_cbs_set_cinc`).
- Risks: `lan937x_internal_phy_read()` returns `0xffff` directly for non-existent PHYs despite taking `u16 *val`, which is a nonstandard error/data convention; `lan937x_set_tune_adj()` ignores return values from `ksz_pread16/pwrite16`; `lan937x_teardown()` is empty; function-local `static const u8 *phy_addr_map` is unnecessary shared state.
- Study notes: trace the setup path in order: `*_switch_init` -> `*_setup` -> `lan937x_config_cpu_port()` -> per-port `lan937x_port_setup()`. The PHY mapping logic is strap-sensitive and variant-sensitive, so it is one of the main correctness points.

## `sources/bpf-next/drivers/net/dsa/microchip/lan937x_reg.h`
- Purpose: register/bitfield map for LAN937x switches, including global control, interrupt, VLAN/LUE, VPHY indirect access, per-port MAC/xMII/classification/shaping, and RGMII timing constants.
- Important symbols: `PORT_CTRL_ADDR()` encodes port-scoped register addresses; `REG_SW_CFG_STRAP_VAL` plus `SW_CASCADE_ID_CFG` / `SW_VPHY_ADD_CFG` feed PHY address remapping; `REG_VPHY_IND_{ADDR,DATA,CTRL}__2` and `VPHY_IND_*` drive indirect PHY transactions; `REG_PORT_XMII_CTRL_{4,5}` plus `PORT_TUNE_ADJ` / `PORT_DLL_RESET` support RGMII delay tuning.
- Dependencies: consumed by `lan937x_main.c` and any other LAN937x-family implementation files; uses standard kernel bitfield helpers like `BIT`, `GENMASK`, `FIELD_PREP`.
- Integration role: hardware ABI surface for the driver. The constants encode lane/port numbering differences, interrupt masks, and timing codes used during setup and phylink configuration.
- Risks: correctness is tightly coupled to datasheet numbering, especially `LAN937X_RGMII_{1,2}_PORT` and delay constants; `FR_MIN_SIZE` is a hard-coded jumbo threshold surrogate; header-only bit definitions make silent misuse easy.
- Study notes: group definitions by functional block rather than numeric order: global control, VPHY access, port MAC/xMII, then RGMII timing. That makes matching the header to `lan937x_main.c` much easier.

## `sources/bpf-next/drivers/net/dsa/mt7530-mdio.c`
- Purpose: MDIO-bus transport frontend for the MediaTek/Airoha switch family. It creates a regmap over MDIO paging semantics, performs device/resource discovery, and hands control to the common `mt7530.c` core.
- Important symbols: `mt7530_regmap_{read,write}()` translate 32-bit switch registers into MDIO page/register accesses; `mt7531_create_sgmii()` allocates per-port regmaps and Lynxi PCS instances for MT7531 SGMII ports; `mt7530_probe()` sets reset/power resources, initializes regmap, and registers the DSA switch.
- Dependencies: common definitions from `mt7530.h`, Linux MDIO/regmap/reset/regulator APIs, OF match data (`mt753x_table`), and `mtk_pcs_lynxi_*` PCS support.
- Integration role: one of two transport-specific entry points for the same switch core; it populates `struct mt7530_priv` with MDIO-specific resources and optional SGMII PCS creation.
- Risks: `mt7530_remove()` unconditionally calls `regulator_disable()` on `core_pwr` and `io_pwr` even though only MT7530 acquires them in probe; cleanup assumes null-safety from external APIs. PCS destroy calls also happen unconditionally for ports 5/6.
- Study notes: separate the file into three concerns: regmap transport encoding, SGMII PCS construction, and probe/remove/shutdown lifecycle. The common core logic lives elsewhere.

## `sources/bpf-next/drivers/net/dsa/mt7530-mmio.c`
- Purpose: MMIO/platform-driver transport frontend for MT7988 and Airoha switch instances, as opposed to the MDIO-connected frontend above.
- Important symbols: OF match table for `"airoha,an7583-switch"`, `"airoha,en7581-switch"`, `"mediatek,mt7988-switch"`; `sw_regmap_config`; `mt7988_probe()` which allocates `mt7530_priv`, gets reset control, maps registers, creates an MMIO regmap, and registers the DSA switch.
- Dependencies: `mt7530.h`, platform-device and regmap MMIO APIs, shared `mt7530_probe_common()` / `mt7530_remove_common()`.
- Integration role: thin bus wrapper that reuses the common DSA switch implementation with `priv->bus = NULL`, which changes behavior in the core (notably locking and stats polling decisions).
- Risks: very little local validation beyond resource presence; all variant-specific behavior is deferred to shared setup logic, so failures will usually surface later in `mt7530.c`.
- Study notes: contrast with `mt7530-mdio.c` to see what the core expects from each transport: MDIO frontends provide a `bus` and indirect register mapping, MMIO frontends provide only a reset line and regmap.

## `sources/bpf-next/drivers/net/dsa/mt7530.c`
- Purpose: main DSA switch implementation for MT7530/MT7621/MT7531/MT7988/EN7581/AN7583. It owns register access helpers, switch setup/reset flows, VLAN/FDB/MDB offload, bridge membership, phylink/PCS operations, IRQ/MDIO setup, stats polling, mirroring, MTU/EEE, and tc TBF shaping.
- Important symbols: low-level access helpers `mt7530_{read,write,rmw}` plus `core_*` MMD-based PLL/TRGMII writes; variant setup paths `mt7530_setup()`, `mt7531_setup()`, `mt7988_setup()`, common `mt7531_setup_common()`; forwarding/VLAN logic in `mt7530_update_port_member()`, `mt7530_port_set_vlan_{aware,unaware}()`, `mt7530_hw_vlan_update()`; FDB logic in `mt7530_fdb_{read,write,cmd}`; phylink/PCS glue in `mt753x_phylink_*` and `mt7530_pcs_ops`; exported device table `mt753x_table[]`.
- Dependencies: extensive DSA/phylink/switchdev infrastructure, MDIO and regmap backends supplied by the transport files, and the large register/struct contract from `mt7530.h`.
- Integration role: family-wide behavior hub. The transport frontends only provide access mechanics and resources; this file defines all switch semantics exposed to DSA and variant-specific initialization.
- Risks: many long setup sequences have limited unwind on failure; `mt7530_port_fdb_dump()` discards callback/error status and always returns `0`; PCS ops are intentionally minimal (`pcs_config`/`pcs_an_restart` no-op); variant branching is dense and easy to regress; bridge link-local trapping is explicitly only partially IEEE 802.1Q conformant per the embedded design note.
- Study notes: read it in layers: register access -> tables/stats/FDB/VLAN primitives -> per-port bridge/VLAN behavior -> chip setup sequences -> phylink/PCS -> probe-common integration. The long comment in `mt753x_trap_frames()` explains a key architectural limitation of CPU-port switches.

## `sources/bpf-next/drivers/net/dsa/mt7530.h`
- Purpose: shared register map, constants, helper macros, and core private data structures for the MT753x family.
- Important symbols: chip IDs in `enum mt753x_id`; major register blocks like `MT753X_MFC`, `MT7530_ATC`, `MT7530_VTCR`, `MT7530_PCR_P`, `MT753X_PMCR_P`, `MT7531_PHY_IAC`; structs `mt7530_priv`, `mt753x_info`, `mt7530_port`, `mt753x_pcs`, `mt7530_hw_vlan_entry`, `mt7530_dummy_poll`; exported helpers `mt7530_probe_common()` / `mt7530_remove_common()` and `mt753x_table[]`.
- Dependencies: used by `mt7530.c`, `mt7530-mdio.c`, and `mt7530-mmio.c`; assumes standard kernel networking constants like `ETH_HLEN`, `ETH_FCS_LEN`.
- Integration role: this is the ABI between the transport frontends and the family core. `mt753x_info` is the per-variant vtable that selects setup routines, PHY access methods, and MAC capabilities.
- Risks: several macros appear malformed if ever used (`ATC_HASH`, `VTCR_VID`, `STAG_VPID` reference `x` without a macro parameter); broad macro-driven variant abstraction makes misuse hard to catch; some masks/bitmaps are wider than the 7-port hardware model because the header spans multiple variants.
- Study notes: start with `struct mt7530_priv` and `struct mt753x_info`, then map which fields are initialized by the frontends versus mutated by the core. That clarifies ownership boundaries quickly.

## `sources/bpf-next/drivers/net/dsa/mv88e6060.c`
- Purpose: standalone DSA driver for the legacy Marvell 88E6060 family, separate from the newer `mv88e6xxx` framework. It handles detection, reset, base switch setup, simple PHY access, and CPU-port trailer tagging.
- Important symbols: `mv88e6060_switch_reset()` drains queues, issues software reset, and polls `GLOBAL_STATUS_INIT_READY`; `mv88e6060_setup_port()` programs forwarding state, trailer tagging on the CPU port, per-port VLAN maps, and association vectors; `mv88e6060_phy_{read,write}()` map switch ports directly to PHY addresses; `mv88e6060_phylink_get_caps()` derives supported interfaces partly from live port status.
- Dependencies: direct nested MDIO access, DSA core, `mv88e6060.h` register definitions.
- Integration role: compact mdio_driver registering a six-port DSA switch with trailer-tag protocol and minimal offload surface.
- Risks: feature surface is intentionally small compared with modern drivers; `mv88e6060_setup_addr()` randomizes the switch source MAC on setup; phylink capability probing depends on reading `PORT_STATUS` at runtime and refuses SNI mode entirely.
- Study notes: unlike the MT753x code, this file is almost entirely single-stage setup logic. The CPU-port model is simpler: trailer tagging plus port-based VLAN maps, with no visible FDB/VLAN offload APIs exposed to DSA.

## `sources/bpf-next/drivers/net/dsa/mv88e6060.h`
- Purpose: register definitions and tiny private state for the Marvell 88E6060 driver.
- Important symbols: `REG_PORT(p)` and `REG_GLOBAL`; per-port registers such as `PORT_STATUS`, `PORT_CONTROL`, `PORT_VLAN_MAP`, `PORT_ASSOC_VECTOR`; global control/reset/ATU registers; `struct mv88e6060_priv` holding MDIO bus, switch address, and `dsa_switch *`.
- Dependencies: consumed directly by `mv88e6060.c`; relies on standard bit macros.
- Integration role: hardware contract for the older 88E6060 implementation, including switch ID values used for detection and reset/control fields used during setup.
- Risks: the comment mentions both single-chip and multi-chip addressing models, but the visible driver only uses direct address arithmetic (`sw_addr + addr`), so unsupported addressing modes would need care elsewhere.
- Study notes: the register naming is much flatter than MT753x. Reading the setup code against this header is straightforward because each configuration step touches only a few fields.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/Kconfig`
- Purpose: build-time configuration for the newer Marvell 88E6xxx DSA fabric driver family, explicitly excluding 88E6060.
- Important symbols/configuration: `NET_DSA_MV88E6XXX` tristate selects `IRQ_DOMAIN`, `NET_DSA_TAG_EDSA`, and `NET_DSA_TAG_DSA`; optional `NET_DSA_MV88E6XXX_PTP` depends on both the switch driver and `PTP_1588_CLOCK`; `NET_DSA_MV88E6XXX_LEDS` defaults to `y` and depends on LED class plus triggers.
- Dependencies: Kconfig ties the driver to DSA core and optional PTP/LED subsystems.
- Integration role: controls whether the composite `mv88e6xxx` object set in the Makefile is built, and whether PTP/LED objects are included.
- Risks: default-enabled LED support increases feature surface unless explicitly disabled; help text says “except 88E6060”, matching the separate legacy driver.
- Study notes: use this file together with the Makefile to understand which source files are always present versus gated by `PTP` and `LEDS`.

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/Makefile`
- Purpose: object composition for the modular `mv88e6xxx` driver family.
- Important symbols/configuration: always-built objects include `chip.o`, global register block handlers, PCS/PHY/SerDes/TCAM/trace/switchdev logic; `hwtstamp.o` and `ptp.o` are gated by `CONFIG_NET_DSA_MV88E6XXX_PTP`; `leds.o` is gated by `CONFIG_NET_DSA_MV88E6XXX_LEDS`; `CFLAGS_trace.o := -I$(src)` exposes local trace headers.
- Dependencies: driven by the Kconfig symbols above and the kernel kbuild system.
- Integration role: reveals the internal subsystem split of the Marvell 88E6xxx driver: core chip logic, per-block helpers, optional timestamping, LEDs, and tracing.
- Risks: feature behavior is spread across many compilation units, so source-level reasoning about the family requires following the object list, not just one `.c` file.
- Study notes: this Makefile is a quick architecture index for the modern Marvell driver family even without opening any of its implementation files.
