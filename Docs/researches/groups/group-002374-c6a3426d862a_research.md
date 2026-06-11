## `sources/bpf-next/drivers/net/dsa/ocelot/seville_vsc9953.c`
Purpose: chip description and platform glue for the Microchip/Microsemi Seville VSC9953 DSA switch, built on the common `felix`/`ocelot` infrastructure.

- Important symbols: `VSC9953_NUM_PORTS`, policer ranges, `vsc9953_port_modes`, large per-block register maps (`vsc9953_*_regmap`), `vsc9953_regfields`, VCAP key/action layouts, `vsc9953_vcap_props`, `vsc9953_reset`, `vsc9953_mdio_bus_alloc`, `seville_info_vsc9953`.
- Configuration/data model: this file mostly supplies static hardware metadata: target resources, target-to-resource names, bitfield descriptions, per-VCAP layout, and port mode capabilities. Ports 0-7 are SERDES-capable; 8-9 are internal.
- Dependencies: `soc/mscc/ocelot*`, `felix.h`, DSA core, phylink PCS (`pcs-lynx`), internal MDIO setup via `mscc_miim_setup`.
- Integration role: `seville_probe()` obtains a single MMIO resource and registers the switch through `felix_register_switch(..., DSA_TAG_PROTO_SEVILLE, &seville_info_vsc9953)`. Runtime behavior is mostly delegated to generic Felix/Ocelot code using the metadata here.
- Reset flow: software reset through `GCB_SOFT_RST_SWC_RST`, SRAM init through `SYS_RESET_CFG_MEM_ENA/MEM_INIT`, then `CORE_ENA`. Polling uses `readx_poll_timeout`.
- Risks: heavy reliance on correct static offsets/bitfield definitions; a wrong offset silently corrupts unrelated hardware state. `vsc9953_mdio_bus_alloc()` ignores PCS creation failures per-port, so missing PCS instances can degrade features without failing probe.
- Study notes: this is primarily a “hardware description” source, not a policy-heavy driver. For behavior, the next place to read is common Felix/Ocelot code that consumes these maps and VCAP descriptors.

## `sources/bpf-next/drivers/net/dsa/qca/Kconfig`
Purpose: Kconfig entry points for Qualcomm Atheros DSA switch drivers in this directory.

- Important symbols: `NET_DSA_AR9331`, `NET_DSA_QCA8K`, `NET_DSA_QCA8K_LEDS_SUPPORT`.
- Configuration: AR9331 and QCA8K are tristate drivers; QCA8K LED support is a dependent bool gated by `LEDS_CLASS` and `LEDS_TRIGGERS`.
- Dependencies: all require `NET_DSA`; both select `REGMAP`; taggers `NET_DSA_TAG_AR9331` and `NET_DSA_TAG_QCA` are auto-selected.
- Integration role: controls whether `ar9331.o`, `qca8k.o`, and optionally `qca8k-leds.o` are built.
- Risks: LED support is compile-time optional and depends on a somewhat unusual `LEDS_CLASS=y || LEDS_CLASS=NET_DSA_QCA8K` expression; feature availability can differ across built-in vs module configs.
- Study notes: useful for understanding feature slicing: base QCA8K switching works without LED offload support.

## `sources/bpf-next/drivers/net/dsa/qca/Makefile`
Purpose: maps QCA DSA Kconfig symbols to object composition.

- Important symbols: `obj-$(CONFIG_NET_DSA_AR9331)`, `obj-$(CONFIG_NET_DSA_QCA8K)`, `qca8k-y`, conditional inclusion of `qca8k-leds.o`.
- Integration role: `qca8k.o` is a composite object built from `qca8k-common.o` and `qca8k-8xxx.o`, plus `qca8k-leds.o` when enabled.
- Dependencies: directly mirrors the Kconfig layering.
- Risks: none in logic, but it reveals that core QCA8K functionality is split between common helpers and chip-family probe/runtime code.
- Study notes: read `qca8k-common.c` and `qca8k-8xxx.c` together; neither is standalone.

## `sources/bpf-next/drivers/net/dsa/qca/ar9331.c`
Purpose: full DSA driver for the AR9331 built-in switch, including regmap-over-MDIO transport, phylink integration, interrupt plumbing, and periodic MIB stats collection.

- Important symbols: `struct ar9331_sw_priv`, `struct ar9331_sw_port`, `ar9331_sw_reset`, `ar9331_sw_mbus_*`, `ar9331_mdio_read/write`, `ar9331_sw_setup`, `ar9331_sw_irq_init`, `ar9331_sw_probe`.
- Register model: many macros define switch-global, per-port, MDIO-master, and MIB regions. Access is unusual: 32-bit switch registers are tunneled over a 16-bit MDIO-like interface with page switching.
- Dependencies: DSA, phylink, regmap, reset controller, irqdomain, OF MDIO helpers, workqueues.
- Integration role: registered as an `mdio_driver`; `probe` creates a custom `regmap_bus`, initializes IRQ domain and DSA structures, then calls `dsa_register_switch`.
- Port setup model: CPU port gets Atheros header mode and membership to all user ports; user ports only reach the upstream CPU port. VLAN registers are used as port membership masks even when 802.1Q filtering is off.
- Phylink behavior: port 0 supports `GMII` and 1 Gbps; ports 1-5 are internal PHY-facing. `mac_config` disables PHY-driven autoconfiguration, while `mac_link_up/down` explicitly programs speed/duplex/flow bits and starts/stops MIB polling.
- Stats path: `regmap_bulk_read` pulls and clears per-port MIBs; delayed work accumulates into software 64-bit stats under `stats_lock`.
- IRQ path: a single top-level PHY interrupt bit is demultiplexed through a 1-entry nested IRQ domain.
- Risks: `ar9331_sw_port_to_priv()` uses pointer arithmetic over the embedded `port[]` array; correct but fragile to struct layout changes. MIB counters auto-clear on read, so unsynchronized alternate readers would lose accounting. `link_up` silently returns on unsupported speed values.
- Study notes: the regmap range/page configuration is central. This file is both hardware transport and switch policy, unlike the more layered QCA8K code.

## `sources/bpf-next/drivers/net/dsa/qca/qca8k-8xxx.c`
Purpose: probe/runtime implementation for the QCA8327/QCA8328/QCA8334/QCA8337 family, including MDIO and management-Ethernet register access, CPU-port configuration, PCS support, internal MDIO bus exposure, and DSA ops wiring.

- Important symbols: `qca8k_split_addr`, `qca8k_set_page`, `qca8k_read_eth/write_eth`, `qca8k_read_mii/write_mii`, `qca8k_mdio_register`, `qca8k_setup`, `qca8k_phylink_*`, `qca8k_pcs_ops`, `qca8k_sw_probe`.
- Access paths: two register transports exist. Legacy access uses paged MII transactions; preferred fast path uses management Ethernet packets over the CPU conduit when available. `qca8k_regmap_update_bits()` tries Ethernet first, then MII.
- Dependencies: DSA, phylink/PCS, regmap, GPIO reset, tag_qca infrastructure, OF parsing, internal/common helpers from `qca8k.h` and `qca8k-common.c`.
- Integration role: this is the family-specific top level. It builds the `regmap`, detects switch ID, registers DSA, and installs DSA/phylink callbacks.
- CPU/PHY topology: ports 0 and 6 are CPU-capable; ports 1-5 are internal PHY/user ports. Internal MDIO bus setup refuses mixed “internal PHY via MDIO master” and “external passthrough MDIO” configurations.
- Phylink/PCS: supports RGMII and SGMII on CPU ports, plus `1000BASE-X` on port 6. `qca8k_pcs_config()` toggles SerDes autoneg and mode in `QCA8K_REG_SGMII_CTRL`.
- Management Ethernet: `qca8k_rw_reg_ack_handler` and `qca8k_mib_autocast_handler` parse special QCA-tagged control packets received from the conduit. Conduit availability is tracked via `conduit_state_change`.
- Setup flow: config parsing, MDIO bus setup, package/power strap fixups, optional LED setup, PCS init, CPU-port enable, MIB enable, default lookup membership, QCA header mode, unknown-frame trap-to-CPU, optional HOL fixup for QCA8337, MTU defaulting, FDB flush.
- Power management: suspend/resume only toggles ports recorded in `port_enabled_map`, then delegates to generic DSA suspend/resume.
- Risks: Ethernet management path is concurrency-heavy and sequence-number based; failure to receive matching acks falls back but may add latency. Several paths ignore return values from helper writes after best-effort cleanup. Hardware-specific conditions are embedded in DT parsing and switch revision checks.
- Study notes: this file handles transport/orchestration; bridge/FDB/VLAN/LAG logic lives mostly in `qca8k-common.c`.

## `sources/bpf-next/drivers/net/dsa/qca/qca8k-common.c`
Purpose: shared operational logic for QCA8K family switching features: register wrappers, MIB description, FDB/VTU management, bridge/STP behavior, VLANs, mirroring, LAG, MTU, EEE, and switch ID validation.

- Important symbols: `ar8327_mib`, `qca8k_fdb_*`, `qca8k_vlan_*`, `qca8k_mib_init`, `qca8k_port_set_status`, `qca8k_port_stp_state_set`, `qca8k_update_port_member`, `qca8k_port_mirror_add/del`, `qca8k_lag_*`, `qca8k_read_switch_id`.
- Dependencies: `qca8k.h`, DSA core, bridge flags, regmap.
- Integration role: exported helpers back the DSA ops table assembled in `qca8k-8xxx.c`.
- FDB logic: accesses the ATU through bulk regmap reads/writes, with `reg_mutex` serializing multi-step transactions. MDB operations reuse FDB entries by adjusting port masks.
- VLAN logic: VTU read/modify/write path supports per-port tagged/untagged membership and PVID programming. VLAN 0 is intentionally treated specially in `qca8k_vlan_add`.
- Port state/bridge logic: lookup state and learning are managed separately; bridge isolation rewrites per-port membership masks while preserving CPU-port reachability.
- Stats: if management Ethernet autocast works, `qca8k_get_ethtool_stats` uses it; otherwise it falls back to direct register reads.
- LAG: only hash TX mode and L2/L2+L3 hashes are accepted, max four member ports, and hash mode is global across all offloaded LAGs.
- Risks: `qca8k_port_mirror_del()` unconditionally logs an error at label `err`, even on success path, because the function falls through to `err:` without a success return. `qca8k_fdb_access()` returns `-1` for table-full on load instead of a standard errno. Multi-step table ops rely on callers consistently holding `reg_mutex`.
- Study notes: this file is the behavioral core of the QCA8K switch family. The mirror-delete logging bug is the most obvious visible code defect in this subset.

## `sources/bpf-next/drivers/net/dsa/qca/qca8k-leds.c`
Purpose: optional LED class/offload support for QCA8K internal PHY port LEDs, including brightness, blink, and `netdev` trigger hardware offload.

- Important symbols: `qca8k_get_enable_led_reg`, `qca8k_get_control_led_reg`, `qca8k_parse_netdev`, `qca8k_led_brightness_set/get`, `qca8k_cled_*`, `qca8k_parse_port_leds`, `qca8k_setup_led_ctrl`.
- Dependencies: LED class APIs, fwnode/device property APIs, regmap, DSA, QCA8K register definitions.
- Integration role: called from `qca8k_setup()` when LED support is compiled in; registers one `led_classdev` per described port LED under DT `ports/.../leds`.
- Hardware model: CPU ports 0 and 6 are unsupported. LED control register layout is irregular, especially for ports 1-3 sharing `QCA8K_LED_CTRL3_REG`, so helper mapping functions are essential.
- Offload model: only `netdev` trigger semantics are supported, converted to hardware rule bits. Non-4Hz blinking falls back to software by returning `-EINVAL`.
- Risks: `qca8k_get_enable_led_reg()` returns `-EINVAL` for unsupported ports, but many callers ignore that return value and proceed using whatever `reg_info` contains. LED naming depends on `priv->internal_mdio_bus->id`, so setup assumes internal MDIO bus registration exists before LED parsing.
- Study notes: good example of feature code tightly coupled to unusual hardware register packing. The trigger mapping is intentionally conservative.

## `sources/bpf-next/drivers/net/dsa/qca/qca8k.h`
Purpose: shared ABI/config header for the QCA8K family, defining register layout, bitfields, IDs, data structures, and cross-file prototypes.

- Important symbols: device IDs, register addresses/bitfields (`QCA8K_REG_*`, `QCA8K_PORT_*`, `QCA8K_ATU_*`, `QCA8K_VTU_*`, etc.), `struct qca8k_priv`, `struct qca8k_match_data`, `struct qca8k_mgmt_eth_data`, `struct qca8k_mib_eth_data`, `struct qca8k_pcs`, `struct qca8k_led`.
- Dependencies: regmap, GPIO, LEDs, DSA QCA tag format.
- Integration role: contract between `qca8k-8xxx.c`, `qca8k-common.c`, and optional LED code.
- Notable design: `qca8k_priv` centralizes transport state, DSA state, management-Ethernet synchronization, PCS objects, and LED objects. `qca8k_match_data` captures chip-family-specific MIB count and ops.
- Risks: many hardware encodings are macro-heavy and easy to misuse; typos become part of the API, e.g. `QCA8K_LED_BLINK_FREQ_SHITF` and `QCA8K_EGREES_*` spellings. `QCA8K_MIB_COUNT` values differ by chip family and must stay aligned with `ar8327_mib`.
- Study notes: treat this as the authoritative hardware/software boundary for QCA8K. Understanding this header makes the C files much easier to read.

## `sources/bpf-next/drivers/net/dsa/qca/qca8k_leds.h`
Purpose: tiny compile-time wrapper for optional LED support.

- Important symbols: `qca8k_setup_led_ctrl`.
- Configuration: when `CONFIG_NET_DSA_QCA8K_LEDS_SUPPORT` is disabled, the helper becomes an inline no-op returning 0.
- Integration role: lets `qca8k-8xxx.c` call LED setup unconditionally without extra `#ifdef`s.
- Risks: none significant; standard optional-feature shim.
- Study notes: confirms LEDs are a pure additive feature.

## `sources/bpf-next/drivers/net/dsa/realtek/Kconfig`
Purpose: Kconfig hierarchy for Realtek DSA support, separating common family enablement from interface drivers and chip subdrivers.

- Important symbols: `NET_DSA_REALTEK`, `NET_DSA_REALTEK_MDIO`, `NET_DSA_REALTEK_SMI`, `NET_DSA_REALTEK_RTL8365MB`, `NET_DSA_REALTEK_RTL8366RB`, `NET_DSA_REALTEK_RTL8366RB_LEDS`.
- Dependencies: common family selects `FIXED_PHY`, `IRQ_DOMAIN`, `REALTEK_PHY`, `REGMAP`; subdrivers depend on at least one interface transport (`SMI` or `MDIO`).
- Integration role: establishes a layered build model: common DSA core, one or more transports, one or more chip drivers.
- Risks: chip subdrivers can be enabled only if at least one transport is enabled; this is intentional but easy to misconfigure.
- Study notes: unlike QCA, Realtek splits transport and chip logic more explicitly in Kconfig.

## `sources/bpf-next/drivers/net/dsa/realtek/Makefile`
Purpose: object composition for Realtek DSA drivers.

- Important symbols: `realtek_dsa.o`, `rtl8366.o`, `rtl8365mb.o`, conditional addition of `realtek-mdio.o`, `realtek-smi.o`, `rtl8366rb-leds.o`.
- Integration role: `realtek_dsa.o` is the common framework object (`rtl83xx.o`) plus selected transport backends; chip drivers build separately.
- Dependencies: mirrors the Kconfig transport/subdriver layering.
- Risks: none in code; structurally it shows that interface and chip support are decoupled.
- Study notes: read transport files together with the common `rtl83xx`/chip files, not in isolation.

## `sources/bpf-next/drivers/net/dsa/realtek/realtek-mdio.c`
Purpose: MDIO transport backend for Realtek switch families using the shared `rtl83xx`/`realtek_priv` infrastructure.

- Important symbols: MDIO indirect access registers (`REALTEK_MDIO_*`), `realtek_mdio_write`, `realtek_mdio_read`, `realtek_mdio_probe/remove/shutdown`, `realtek_mdio_info`.
- Dependencies: `realtek.h`, `realtek-mdio.h`, `rtl83xx.h`, regmap, mdiobus locking.
- Integration role: provides `reg_read`/`reg_write` callbacks for the common probe path, then registers/unregisters the DSA switch through shared helpers.
- Transport model: register access is not direct clause-22 PHY access; it writes an opcode/address/data sequence into reserved MDIO registers at the switch’s MDIO address.
- Locking: all bus accesses are serialized with `bus->mdio_lock`.
- Risks: no polling/ack phase is visible, so correctness depends on the device’s indirect MDIO interface being synchronous enough for immediate readback after command issue.
- Study notes: much thinner than the QCA transport code because most policy is delegated to common Realtek infrastructure not shown here.

## `sources/bpf-next/drivers/net/dsa/realtek/realtek-mdio.h`
Purpose: transport-availability shim for MDIO-backed Realtek support.

- Important symbols: `realtek_mdio_driver_register/unregister`, `realtek_mdio_probe/remove/shutdown`.
- Configuration: when `CONFIG_NET_DSA_REALTEK_MDIO` is off, register/unregister become no-ops and probe returns `-ENOENT`.
- Integration role: allows chip/common code to reference MDIO transport helpers without local preprocessor clutter.
- Risks: none significant.
- Study notes: same pattern as the QCA LED optional wrapper, but for transport enablement.

## `sources/bpf-next/drivers/net/dsa/realtek/realtek-smi.c`
Purpose: SMI bit-banged transport backend for Realtek switch families using GPIOs for a proprietary management protocol.

- Important symbols: `realtek_smi_start/stop`, `realtek_smi_write_bits/read_bits`, `realtek_smi_wait_for_ack`, `realtek_smi_read_reg`, `realtek_smi_write_reg`, `realtek_smi_probe/remove/shutdown`.
- Dependencies: GPIO descriptors, spinlocks, delays, platform driver model, shared `realtek_priv`/`rtl83xx` infrastructure.
- Integration role: supplies `reg_read`/`reg_write` callbacks for shared chip logic, and provides a special no-ACK writer for soft reset.
- Protocol model: toggles `mdc`/`mdio` lines manually, writes command/address/data bytes, and expects per-byte ACK bits. Timing is determined by `priv->variant->clk_delay`.
- Locking: low-level transfers run under `spin_lock_irqsave(&priv->lock)` because the transaction is GPIO-timed and must not be interleaved.
- Risks: depends on GPIO direction/value operations being reliable at the requested timing. ACK retry count is fixed and small. Any incorrect GPIO polarity or timing variant data breaks all access.
- Study notes: the explicit “no ACK on soft reset” path is a useful clue that upper layers may reset the chip by writing a register that immediately kills the transport response.

## `sources/bpf-next/drivers/net/dsa/realtek/realtek-smi.h`
Purpose: transport-availability shim for SMI-backed Realtek support.

- Important symbols: `realtek_smi_driver_register/unregister`, `realtek_smi_probe/remove/shutdown`.
- Configuration: stubs compile away platform transport support when `CONFIG_NET_DSA_REALTEK_SMI` is disabled.
- Integration role: lets higher layers register SMI drivers conditionally without local `#ifdef`s.
- Risks: none significant.
- Study notes: mirrors `realtek-mdio.h`.

## `sources/bpf-next/drivers/net/dsa/realtek/realtek.h`
Purpose: central shared header for Realtek DSA support, defining the common private object, chip ops/variant abstractions, VLAN/MIB helper structs, and exported helper prototypes.

- Important symbols: `struct realtek_priv`, `struct realtek_ops`, `struct realtek_variant`, `struct rtl8366_vlan_mc`, `struct rtl8366_vlan_4k`, `struct rtl8366_mib_counter`, helper prototypes like `rtl8366_*`, exported variants `rtl8366rb_variant`, `rtl8365mb_variant`.
- Dependencies: PHY, platform device, GPIO, reset control, DSA.
- Integration role: this is the interface contract between common Realtek infrastructure, transport backends (`realtek-mdio.c`, `realtek-smi.c`), and chip-specific logic.
- Design model: `realtek_priv` mixes transport resources, regmaps (locked and nolock), DSA switch state, IRQ domain, variant pointers, VLAN state, and per-chip opaque storage. `realtek_ops` is the per-chip behavioral vtable; `realtek_variant` binds it to transport timing and DSA/phylink ops.
- Risks: shared state is broad and mutation-heavy; transport, chip, and DSA lifecycles all converge on `realtek_priv`. Correctness depends on consistent lock discipline around `map_lock`, `lock`, and bus-level synchronization implemented elsewhere.
- Study notes: this header shows Realtek’s layering clearly: transport-specific register access under a generic per-chip ops table, with DSA-facing behavior supplied by variant data and helper libraries.
