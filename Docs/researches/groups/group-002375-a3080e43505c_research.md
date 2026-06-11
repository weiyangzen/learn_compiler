## `sources/bpf-next/drivers/net/dsa/realtek/rtl8365mb.c`
- Purpose: DSA subdriver for Realtek RTL8365MB-family switches over SMI/MDIO, covering chip detection, reset/init “jam tables”, CPU tagging, external port phylink setup, IRQ demux, PHY indirect access, and MIB/statistics handling.
- Important symbols/configuration: dense register map/macros for chip ID/reset/IRQ/PHY indirect access/CPU control/MIBs; `rtl8365mb_chip_info` and `rtl8365mb_chip_infos[]` select supported silicon variants and external interface capabilities; `rtl8365mb_cpu`, `rtl8365mb_port`, `rtl8365mb` hold runtime state; `rtl8365mb_variant` binds DSA ops, Realtek ops, command bytes, and chip-private size.
- Dependencies: kernel regmap, irqdomain, phylink, DSA, OF properties (`tx-internal-delay-ps`, `rx-internal-delay-ps`, `interrupt-controller`, `mdio`), and Realtek common helpers from `realtek.h`, `realtek-smi.h`, `realtek-mdio.h`, `rtl83xx.h`.
- Integration role: registers both platform and MDIO front-ends; `rtl8365mb_setup()` resets and initializes the ASIC, configures CPU ports and isolation, sets default STP/learning, registers user MDIO via `rtl83xx_setup_user_mdio()`, and exposes DSA/phylink callbacks for stats, MTU, STP, VLAN-adjacent port isolation, and CPU tag protocol switching.
- Risks: only RGMII is implemented despite hardware macros for other modes; chip init relies on vendor-derived jam tables and a “magic register” access sequence; MIB reads require serialized register sequences and use delayed work because `get_stats64` is atomic; IRQ support only handles link-change and has no per-port masking in hardware; many limits/macros are family-generic but support is narrow.
- Study notes: focus on indirect PHY OCP access flow, external interface force-mode sequencing relative to phylink callbacks, and the distinction between synchronous ethtool MIB reads vs cached `stats64` polling.

## `sources/bpf-next/drivers/net/dsa/realtek/rtl8366-core.c`
- Purpose: shared helper library for RTL8366-family Realtek drivers, mainly VLAN member-configuration management and generic ethtool-string/stat plumbing.
- Important symbols/configuration: `rtl8366_obtain_mc()` finds, allocates, or recycles VLAN member-config table entries; exported helpers `rtl8366_set_vlan`, `rtl8366_set_pvid`, `rtl8366_enable_vlan4k`, `rtl8366_enable_vlan`, `rtl8366_reset_vlan`, `rtl8366_vlan_add`, `rtl8366_vlan_del`, plus generic stat/string getters.
- Dependencies: relies entirely on `realtek_priv->ops` hooks supplied by chip drivers (`get_vlan_mc`, `set_vlan_mc`, `get_vlan_4k`, `set_vlan_4k`, `set_mc_index`, `get_mib_counter`, `is_vlan_valid`, enable hooks) and DSA/switchdev VLAN objects.
- Integration role: factorizes common logic so chip drivers such as RTL8366RB only need to implement primitive table/register operations; bridges DSA VLAN requests into Realtek member-config + 4K VLAN table programming.
- Risks: MC-table recycling can replace unused entries based only on current port mappings; `rtl8366_vlan_del()` updates member-config entries but visible code does not also clear the 4K entry; enabling/disabling VLAN and 4K VLAN has ordering assumptions encoded here.
- Study notes: read this together with a concrete chip driver to see how `priv->num_vlan_mc`, `priv->vlan_enabled`, and `priv->vlan4k_enabled` shape behavior.

## `sources/bpf-next/drivers/net/dsa/realtek/rtl8366rb-leds.c`
- Purpose: optional LED-class integration for RTL8366RB port LEDs, exposing per-port/per-group LEDs as Linux LED class devices when configured.
- Important symbols/configuration: `rtl8366rb_led_group_port_mask()` maps LED group/port to register bits; `rb8366rb_get_port_led()` and `rb8366rb_set_port_led()` read/write manual LED state; `rtl8366rb_setup_led()` builds `led_classdev` instances from firmware child nodes; `rtl8366rb_setup_leds()` walks DSA ports and `leds` OF subnodes.
- Dependencies: regmap, LED subsystem, DSA port objects, OF/fwnode properties, and RTL8366RB LED register/macros from `rtl8366rb.h`; depends on `rb8366rb_set_ledgroup_mode()` from the core chip driver.
- Integration role: converts static DT LED descriptions into runtime LED devices, and forces LED groups into manual mode when a user-controlled LED is toggled.
- Risks: manual LED control changes the whole LED group mode shared across ports, so one LED class device can affect hardware-trigger behavior for the entire group; setup performs immediate hardware writes based on default state; error strings swap port/group argument order in at least one path.
- Study notes: useful to pair with `rtl8366rb.h` to understand shared-group semantics and why `realtek,disable-leds` exists in the common probe path.

## `sources/bpf-next/drivers/net/dsa/realtek/rtl8366rb.c`
- Purpose: full DSA subdriver for RTL8366RB, handling detection, reset, vendor jam-table initialization, CPU tagging, VLAN tables, IRQ cascade, phylink, bridging/isolation, MTU, and PHY register access.
- Important symbols/configuration: very large register/mask set for switch global config, port control, VLAN/MC tables, MIBs, IRQs, LED registers, and PHY access; `rtl8366rb_mib_counters[]` describes ethtool stats; multiple `rtl8366rb_init_jam_*` tables choose silicon/router-specific initialization; `rtl8366rb_variant` wires the driver into the Realtek framework.
- Dependencies: DSA, phylink, regmap, IRQ domain, OF IRQs, bridge/VLAN APIs, shared helpers from `rtl8366-core.c`, common Realtek frontend code, and optional LED support through `rtl8366rb_setup_leds()`.
- Integration role: implements chip-specific `realtek_ops` primitives consumed by the common RTL8366 helpers, and chip-specific `dsa_switch_ops` for bridge join/leave, VLAN filtering, STP, fast-age, MTU, and port enable/disable; registers both SMI and MDIO management transports.
- Risks: initialization is heavily vendor-sequence-driven and even board-specific via `of_machine_is_compatible`; CPU MAC address is randomized each boot; VLAN validity changes depending on 4K mode; bridging is enforced by port-isolation registers rather than full switch fabric configuration; IRQ trigger switch lacks an explicit default/error branch for unsupported trigger types.
- Study notes: key flows are `rtl8366rb_setup()`, the VLAN table helpers, and the bridge join/leave isolation logic. Compare with `rtl8366-core.c` to separate generic VLAN logic from chip register encoding.

## `sources/bpf-next/drivers/net/dsa/realtek/rtl8366rb.h`
- Purpose: RTL8366RB-specific shared header for constants, LED register layout, optional LED data structures, and the chip-private runtime struct.
- Important symbols/configuration: port/PHY/LED-group counts, LED register/mask macros, `enum rtl8366_ledgroup_mode`, `struct rtl8366rb_led`, `struct rtl8366rb` with per-port MTU cache and PVID state, and prototype for `rb8366rb_set_ledgroup_mode()`.
- Dependencies: `realtek.h`, LED subsystem types behind `CONFIG_NET_DSA_REALTEK_RTL8366RB_LEDS`, and the core driver/LED helper source files that consume these declarations.
- Integration role: centralizes RTL8366RB-specific ABI between `rtl8366rb.c` and `rtl8366rb-leds.c`, especially around shared LED-group semantics and chip-private storage sizing.
- Risks: compile-time stubs hide LED functionality entirely when the LED option is off, so behavior depends materially on Kconfig; comments note LED manual-control registers are ignored unless the corresponding group is in `FORCE` mode.
- Study notes: this header explains why LED control is group-oriented rather than individual and why `struct rtl8366rb` needs both MTU and PVID software shadow state.

## `sources/bpf-next/drivers/net/dsa/realtek/rtl83xx.c`
- Purpose: common Realtek DSA support layer for regmap locking, common probe/reset flow, user MDIO bus registration, DSA switch registration, shutdown, and minor lifecycle helpers.
- Important symbols/configuration: `rtl83xx_lock()` / `rtl83xx_unlock()` are exported regmap lock hooks; `rtl83xx_setup_user_mdio()` registers an OF-backed internal MDIO bus using chip-specific `phy_read`/`phy_write`; `rtl83xx_probe()` allocates `realtek_priv`, initializes two regmaps (`map` with locking and `map_nolock` without), handles reset GPIO/reset-controller; `rtl83xx_register_switch()` calls chip `detect()` then `dsa_register_switch()`.
- Dependencies: regmap, OF MDIO, DSA core, reset-controller/GPIO APIs, `realtek_variant` metadata from chip drivers, and `realtek_priv` layout from `realtek.h`.
- Integration role: abstracts transport-independent setup so individual chip files only provide register IO callbacks, variant metadata, and chip ops; it is the glue between SMI/MDIO front-end drivers and per-chip DSA drivers.
- Risks: `rtl83xx_setup_user_mdio()` hard-requires an `mdio` child node; `map_nolock` is only safe when callers manually serialize with `rtl83xx_lock`; reset sequencing is best-effort and logs warnings instead of hard failing after assert/deassert errors.
- Study notes: understand the dual-regmap pattern first; many Realtek chip drivers depend on it for multi-register sequences that must not self-deadlock.

## `sources/bpf-next/drivers/net/dsa/realtek/rtl83xx.h`
- Purpose: small public header for the shared RTL83xx Realtek support layer.
- Important symbols/configuration: `struct realtek_interface_info` defines low-level `reg_read`/`reg_write` callbacks; declares exported helpers for locking, MDIO setup, probe/register/shutdown/remove, and reset assert/deassert.
- Dependencies: consumers are Realtek front-end drivers and per-chip subdrivers; the API assumes `struct realtek_priv`, `struct dsa_switch`, and `struct device` from included kernel headers elsewhere.
- Integration role: formalizes the boundary between transport drivers (`realtek_smi`, `realtek_mdio`), common core (`rtl83xx.c`), and chip-specific implementations.
- Risks: minimal type information here means most semantics are contractual, not enforced; callers must already understand regmap locking and lifecycle ordering from the `.c` implementation.
- Study notes: best read after `rtl83xx.c`; by itself it is only an interface surface.

## `sources/bpf-next/drivers/net/dsa/rzn1_a5psw.c`
- Purpose: DSA driver for the Renesas RZ/N1 A5PSW integrated switch, implementing register-level setup, bridge/isolation behavior, VLAN/FDB management, phylink/PCS integration, stats, MDIO, and platform probe/remove/shutdown.
- Important symbols/configuration: `a5psw_stats[]` enumerates ethtool counters; many helpers manipulate standalone-vs-bridged behavior (`a5psw_port_set_standalone`, flooding/learning bits, management-forward pattern), lookup-table/FDB control (`a5psw_lk_execute_ctrl`, `a5psw_port_fdb_*`), VLAN resource entries, and MDIO command/status registers; `a5psw_switch_ops` and `a5psw_phylink_mac_ops` expose DSA/phylink integration.
- Dependencies: MMIO via `readl/writel`, clocks, OF/MDIO, DSA/phylink, optional PCS objects from `pcs-rzn1-miic`, and register definitions from `rzn1_a5psw.h`.
- Integration role: platform driver instantiates a `dsa_switch`, optionally an MDIO bus and per-port PCS handles, then programs the switch so the designated CPU port becomes the management/tagged path and user ports start in isolated standalone mode.
- Risks: hardware FDB is VID-unaware in visible code, so deleting one MAC for one VID may effectively remove another; bridge offload supports only a single bridge device; VLAN table space is limited to `A5PSW_VLAN_COUNT`; stats use a shared latched hiword mechanism and assume read order correctness; probe path relies on the CPU port being exactly `A5PSW_CPU_PORT`.
- Study notes: the most important model is that isolation/forwarding is expressed through management-forward patterns plus flooding/learning masks, not through a conventional per-port VLAN matrix alone.

## `sources/bpf-next/drivers/net/dsa/rzn1_a5psw.h`
- Purpose: register map and driver-private definitions for the Renesas A5PSW driver.
- Important symbols/configuration: exhaustive MMIO offsets and bitfields for port enablement, VLAN modes/resources, FDB lookup engine, management tagging, MDIO, port MAC config, and statistics; constants for port count, CPU port, VLAN capacity, MTU/tag overhead; `struct fdb_entry` / `union lk_data` model hardware lookup-table layout; `struct a5psw` stores MMIO base, clocks, MDIO bus, PCS pointers, DSA switch, locks, bridged-port mask, and bridge device.
- Dependencies: kernel clock/platform/OF/PCS/DSA APIs and the C implementation in `rzn1_a5psw.c`.
- Integration role: acts as the hardware ABI description consumed by the driver’s register helpers and lookup-table/VLAN/FDB logic.
- Risks: bitfield-packed `struct fdb_entry` is hardware-layout-sensitive; comments note extra MTU headroom for two VLAN tags plus an 8-byte management tag, so size calculations must stay aligned with hardware tagging behavior.
- Study notes: map the `A5PSW_LK_*`, `A5PSW_VLAN_*`, and `A5PSW_MGMT_*` groups first; most driver logic is straightforward once those subsystems are understood.

## `sources/bpf-next/drivers/net/dsa/sja1105/Kconfig`
- Purpose: Kconfig entry points for the NXP SJA1105/SJA1110 DSA family and optional feature subsets.
- Important symbols/configuration: `NET_DSA_SJA1105` selects core dependencies (`NET_DSA_TAG_SJA1105`, `PCS_XPCS`, `PACKING`, `CRC32`) and depends on `SPI` plus optional PTP clock support; feature toggles `NET_DSA_SJA1105_PTP`, `NET_DSA_SJA1105_TAS`, and `NET_DSA_SJA1105_VL` are layered and constrained by PTP/TAPRIO support.
- Dependencies: Kconfig dependencies encode build-time contracts with SPI transport, PTP clock infrastructure, and taprio qdisc support.
- Integration role: controls which source files in the SJA1105 directory are compiled and which capabilities appear in the driver.
- Risks: TAS and VL are only available through a strict chain of enabled features; `NET_DSA_SJA1105_TAS` has a mixed built-in/module dependency condition that matters for build combinations.
- Study notes: pair with the Makefile to see exactly which optional translation units each symbol enables.

## `sources/bpf-next/drivers/net/dsa/sja1105/Makefile`
- Purpose: build manifest for the SJA1105 driver objects.
- Important symbols/configuration: base `sja1105-objs` includes SPI, main, MDIO, flower, ethtool, devlink, clocking, static config, and dynamic config objects; optional object files are conditionally appended for PTP, TAS, and VL based on Kconfig symbols.
- Dependencies: mirrors the Kconfig feature split and assumes `CONFIG_NET_DSA_SJA1105` produces a single `sja1105.o` composite object.
- Integration role: defines the compilation/link composition of the driver, making feature gating explicit at file granularity.
- Risks: optional subsystems are hard-separated by translation unit, so missing config symbols remove code entirely rather than leaving runtime stubs.
- Study notes: useful for orienting where capabilities declared in `sja1105.h` are actually implemented.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105.h`
- Purpose: central internal header for the SJA1105/SJA1110 driver family, collecting hardware abstractions, private runtime state, feature structs, enums, macros, and cross-file function prototypes.
- Important symbols/configuration: timing/delay conversion macros for RGMII; `struct sja1105_regs` abstracts per-family register addresses; `struct sja1105_info` describes chip capabilities, ops, interface support, and register sets; `struct sja1105_private` is the main runtime object with static config, per-port PHY mode/delays, flood masks, multiple locks, MDIO/PCS/PTP/TAS/devlink state; rule/flow-block structures support flower/VL offload.
- Dependencies: DSA, PTP, 8021q tagging, SPI, mutex/spinlock, static/dynamic config headers, and optional TAS/PTP subsystems.
- Integration role: this is the internal ABI for all SJA1105 source files; almost every translation unit will consume `sja1105_private`, `sja1105_info`, and the exported helper prototypes declared here.
- Risks: the header encodes many family differences through function pointers and register tables, so correctness depends on selecting the right `sja1105_info`; private state is complex and highly concurrent, with separate locks for management frames, FDB, timestamp ID, and dynamic config.
- Study notes: start with `sja1105_info` and `sja1105_private`; they explain how one codebase spans E/T, P/Q/R/S, and SJA1110 variants without scattering `if` logic everywhere.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_clocking.c`
- Purpose: implements clock-tree and pad/delay configuration for SJA1105/SJA1110 ports across MII, RMII, RGMII, plus SJA1110 microcontroller clock disabling.
- Important symbols/configuration: packed CGU/pad structs (`sja1105_cgu_idiv`, `sja1105_cgu_pll_ctrl`, `sja1105_cgu_mii_ctrl`, `sja1105_cfg_pad_mii`, `sja1105_cfg_pad_mii_id`, `sja1110_cgu_outclk`) and their packers; per-interface setup helpers (`sja1105_mii_clocking_setup`, `sja1105_rmii_clocking_setup`, `sja1105_rgmii_clocking_setup`); exported entry points `sja1105_clocking_setup_port`, `sja1105_clocking_setup`, `sja1105pqrs_setup_rgmii_delay`, `sja1110_setup_rgmii_delay`, `sja1110_disable_microcontroller`.
- Dependencies: `sja1105_xfer_buf()` SPI register transport, register-address tables in `priv->info->regs`, static config entries for XMII mode and MAC speed, and kernel packing helpers.
- Integration role: translates abstract per-port PHY interface/speed/delay configuration into CGU and pad-register programming; reused by higher-level setup and phylink reconfiguration paths.
- Risks: RGMII delay programming is hardware-specific and intentionally two-stage on P/Q/R/S due to delay-line relock behavior; accepted IDIV factors are narrowly constrained; many register writes are skipped silently when a register address is marked reserved for that chip family.
- Study notes: follow `sja1105_clocking_setup_port()` first, then drill into interface-specific helpers; the code is mostly a hardware programming cookbook wrapped behind `sja1105_info`.

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_devlink.c`
- Purpose: devlink support focused on exposing SJA1105 static configuration snapshots as a devlink region and reporting fixed ASIC identity.
- Important symbols/configuration: `sja1105_static_config_get_max_size()` synthesizes a maximal config length from table ops; `sja1105_region_static_config_snapshot()` allocates a region-sized buffer and serializes the current static config; `sja1105_regions[]` currently defines one region, `"static-config"`.
- Dependencies: DSA devlink helpers, static-config helpers (`sja1105_static_config_init`, `sja1105_static_config_get_length`, `static_config_buf_prepare_for_upload`), and `sja1105_private->info`.
- Integration role: adds operational introspection without altering datapath behavior; setup/teardown helpers are called from the main driver to create and destroy devlink regions.
- Risks: region sizing is dynamic and depends on implemented table ops, so new table implementations change snapshot sizes; snapshot allocates `max_len` but only packs current config length, leaving unused tail bytes in the region buffer.
- Study notes: small file, but useful for understanding how the driver treats “static config” as a first-class serialized artifact distinct from dynamic runtime programming.
