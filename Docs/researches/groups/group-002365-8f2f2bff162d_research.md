## `sources/bpf-next/drivers/net/dsa/bcm_sf2.c`
- Purpose: primary DSA driver for Broadcom Starfighter 2 switches, covering probe/remove, register mapping, MDIO indirection, port enable/disable, phylink callbacks, suspend/resume, WoL, IRQ handling, and per-SoC register layout selection.
- Important symbols/config:
  `bcm_sf2_sw_probe()`, `bcm_sf2_sw_setup()`, `bcm_sf2_port_setup()/bcm_sf2_port_disable()`, `bcm_sf2_imp_setup()`, `bcm_sf2_sw_mac_*()`, `bcm_sf2_mdio_register()`, `bcm_sf2_of_match`, and per-chip `bcm_sf2_*_data` tables.
  Register-selection helpers such as `bcm_sf2_reg_rgmii_cntrl()`, `bcm_sf2_reg_led_base()`, and `bcm_sf2_port_override_offset()` abstract SoC differences.
- Dependencies: tightly coupled to DSA core, phylink, phylib/MDIO, clocks/reset control, OF/device-tree parsing, and the shared Broadcom `b53` layer plus local CFP support (`bcm_sf2_cfp_*`).
- Integration role: this file is the orchestration layer; it binds platform resources, exposes `dsa_switch_ops`, delegates VLAN/FDB/EEE/bridge behavior to `b53`, and handles SF2-specific hardware sequencing around those generic helpers.
- Risks:
  unsupported port/device cases fall back to `REG_SWITCH_STATUS` after `WARN_ONCE`, which avoids crashing but can hide bad DT/port assumptions.
  `bcm_sf2_crossbar_setup()` has a `FIXME` dead branch for SERDES on BCM4908, so that mode is visibly unfinished here.
  `bcm_sf2_mdio_register()` mutates DT properties (`phandle`, `linux,phandle`) and unregisters PHY devices as a workaround, which is fragile and worth tracing carefully during MDIO/debug work.
  `bcm_sf2_sw_resume()` re-enters setup via `ds->ops->setup(ds)`, so resume correctness depends on setup being idempotent enough for already-known software state.
- Study notes: follow the lifecycle in order: `probe -> reset/crossbar/GPHY/MDIO/CFP -> b53_switch_register -> dsa ops`. For runtime behavior, port power/memory/clock handling and phylink override registers are the key SF2-specific pieces.

## `sources/bpf-next/drivers/net/dsa/bcm_sf2.h`
- Purpose: private driver header defining SF2 state, low-level MMIO helpers, interrupt-mask helpers, and CFP function declarations.
- Important symbols/config:
  `struct bcm_sf2_priv` is the central state carrier.
  `struct bcm_sf2_hw_params`, `struct bcm_sf2_port_status`, and `struct bcm_sf2_cfp_priv` split hardware discovery, per-port state, and classifier bookkeeping.
  `SF2_IO_MACRO`, `SF2_IO64_MACRO`, and `SWITCH_INTR_L2` generate accessor/mask helpers.
- Dependencies: includes DSA, reset/clock/MMIO primitives, Broadcom `b53_priv.h`, and local register definitions in `bcm_sf2_regs.h`.
- Integration role: shared contract between the core driver and CFP implementation; also the place where 64-bit indirect register access is serialized via `indir_lock`.
- Risks:
  64-bit access depends on latched ancillary registers and the generated helpers; any bypass of these helpers can break atomicity.
  `port_sts` is sized to `DSA_MAX_PORTS`, so callers must respect detected `num_ports`.
- Study notes: read this before `bcm_sf2.c` and `bcm_sf2_cfp.c`; it explains most opaque fields and the register-access model.

## `sources/bpf-next/drivers/net/dsa/bcm_sf2_cfp.c`
- Purpose: implements SF2 CFP/rxnfc support, including ethtool classifier rule storage, IPv4/IPv6 TCAM programming, action/policer RAM programming, rule replay on resume, and CFP statistics export.
- Important symbols/config:
  `struct cfp_rule` mirrors user-installed rules in software.
  UDF layouts `udf_tcpip4_layout` and `udf_tcpip6_layout` define how packet fields are sliced into TCAM words.
  Main entry points are `bcm_sf2_get_rxnfc()`, `bcm_sf2_set_rxnfc()`, `bcm_sf2_cfp_rst()`, `bcm_sf2_cfp_resume()`, and the IPv4/IPv6 rule writers.
- Dependencies: ethtool flow-spec/rxnfc APIs, flow dissector helpers, DSA port/VLAN hooks, and the MMIO/register helpers from the SF2 core/header.
- Integration role: extends the base switch driver with hardware packet classification and per-rule counters while keeping a software mirror for lookups, deletes, and suspend/resume restoration.
- Risks:
  IPv6 rules consume two TCAM entries and use chaining; deletion and restore logic depends on `unique` bookkeeping being correct.
  Rule insertion may call `port_vlan_add()` as a side effect for VLAN-matched flows; classifier behavior is therefore coupled to VLAN egress setup.
  Stored software rules keep original flow specs, then `bcm_sf2_invert_masks()` is applied on readback; debugging rxnfc behavior requires remembering that mask representation flips.
- Study notes: the UDF slicing helpers are the core hardware-specific logic. For behavior, trace `bcm_sf2_cfp_rule_set() -> _rule_insert() -> ipv4/ipv6_rule_set()`.

## `sources/bpf-next/drivers/net/dsa/bcm_sf2_regs.h`
- Purpose: register map and bitfield definitions for the SF2 switch core, interrupt blocks, ACB, CFP, LED control, and RGMII/override registers.
- Important symbols/config:
  `enum bcm_sf2_reg_offs` indexes indirect register-offset tables.
  Macros like `CORE_STS_OVERRIDE_*`, `CORE_CFP_*`, `ACB_*`, `P_IRQ_MASK`, `SF2_NUM_EGRESS_QUEUES`, and `CFP_NUM_RULES` drive most of the other files.
- Dependencies: consumed by `bcm_sf2.c`, `bcm_sf2.h`, and `bcm_sf2_cfp.c`.
- Integration role: ABI-like hardware contract for this driver subset; per-SoC code maps abstract indices to concrete offsets, then these macros define in-register semantics.
- Risks:
  correctness depends on pairing these generic field macros with the right per-SoC offset tables.
  Some register families have alternate layouts (`*_IMP2`, `*_GMIIP2_PORT`), so using the wrong accessor path is easy when extending support.
- Study notes: treat this as the hardware dictionary. The CFP section is especially important because the TCAM packing code writes raw words built from these macros.

## `sources/bpf-next/drivers/net/dsa/dsa_loop.c`
- Purpose: mock/loopback DSA driver used for exercising DSA infrastructure with a fake MDIO-backed switch model.
- Important symbols/config:
  `struct dsa_loop_priv`, `struct dsa_loop_port`, VLAN table `vlans[]`, fake PHY MIB counters, and `dsa_loop_driver` ops.
  Module init creates a synthetic MDIO switch device on `fixed-0` and several fixed PHYs.
- Dependencies: DSA core, MDIO/fixed PHY infrastructure, bridge/VLAN APIs, devlink resource helpers, and a host netdev named by platform data (`eth0` here).
- Integration role: test scaffold rather than production hardware support; exposes basic bridge/VLAN/MTU/phylink callbacks and records PHY access statistics.
- Risks:
  behavior is intentionally skeletal: many ops only log and update simple software state.
  global statics `phydevs[]` and `switch_mdiodev` make this a singleton-style test driver.
  successful probe depends on a fixed PHY bus and an `eth0` netdev existing.
- Study notes: good entry point for understanding DSA callback expectations without vendor register complexity. Devlink resource usage for the VLAN table is also easy to follow here.

## `sources/bpf-next/drivers/net/dsa/hirschmann/Kconfig`
- Purpose: build-time option for the Hirschmann Hellcreek TSN DSA driver.
- Important symbols/config:
  `CONFIG_NET_DSA_HIRSCHMANN_HELLCREEK` is tristate, depends on `NET_DSA`, `PTP_1588_CLOCK`, `LEDS_CLASS`, `NET_SCH_TAPRIO`, and `HAS_IOMEM`, and selects `NET_DSA_TAG_HELLCREEK`.
- Dependencies: explicitly reflects the driver’s hardware timestamping/PTP, LED, and taprio/Qbv requirements.
- Integration role: enables the Hellcreek object build and ensures its subsystem prerequisites are present.
- Risks: none in code flow, but the dependency list shows the driver is not a minimal Ethernet switch; TSN/PTP support is fundamental.
- Study notes: the Kconfig dependencies map directly onto functionality implemented in `hellcreek.c`, `hellcreek_ptp.c`, and `hellcreek_hwtstamp.c`.

## `sources/bpf-next/drivers/net/dsa/hirschmann/Makefile`
- Purpose: object composition for the Hellcreek driver.
- Important symbols/config:
  builds `hellcreek_sw.o` from `hellcreek.o`, `hellcreek_ptp.o`, and `hellcreek_hwtstamp.o` when `CONFIG_NET_DSA_HIRSCHMANN_HELLCREEK` is enabled.
- Dependencies: ties the core switch logic to the separate PTP and hardware-timestamp support units.
- Integration role: shows the intended split of responsibilities across the three C files.
- Risks: none visible; simple build glue.
- Study notes: use this to understand file boundaries before reading implementation.

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek.c`
- Purpose: main DSA driver for Hirschmann Hellcreek TSN switches, covering hardware detection, VLAN/FDB management, bridge/STP behavior, devlink resources/regions, taprio/Qbv offload, and platform-driver lifecycle.
- Important symbols/config:
  `struct hellcreek_counter[]` defines ethtool stats.
  Core helpers include `hellcreek_detect()`, `hellcreek_setup()`, VLAN helpers (`hellcreek_apply_vlan()` etc.), FDB helpers, `hellcreek_port_setup_tc()`, and `hellcreek_probe()`.
  `hellcreek_ds_ops` wires DSA, PTP, hwtstamp, bridge, VLAN, FDB, and taprio callbacks together.
- Dependencies: local headers, DSA core, bridge/VLAN APIs, devlink, taprio offload APIs, MMIO polling, and platform data from OF match.
- Integration role: central policy/control layer for the switch. It configures baseline switch state, uses local PTP/timestamp modules for time-sensitive features, and exposes rich management/state surfaces via devlink and ethtool.
- Risks:
  VLAN awareness is global (`ds->vlan_filtering_is_global = true`), so mixed per-port filtering modes are intentionally unsupported.
  FDB lookup scans hardware linearly and uses documented vendor workarounds for pointer reset; this is simple but potentially expensive and hardware-fragile.
  `hellcreek_port_prechangeupper()` appears to use `used = used && test_bit(...)`, starting from `true`; it effectively rejects only if every other user port already has that VID bitmap bit set, which may or may not match the intended “same VLAN on multiple standalone ports” restriction.
  Taprio start logic depends on software-tracked PTP time and delayed work when base time is too far out.
- Study notes: read `hellcreek_setup()` first, then the VLAN/FDB sections, then taprio scheduling. The driver uses shadow copies (`swcfg`, `vidmbrcfg`, per-port `ptcfg`) heavily, so state updates are usually write-through cached.

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek.h`
- Purpose: private header for Hellcreek state, register definitions, per-port/per-PTP structures, and helper container macros.
- Important symbols/config:
  `struct hellcreek`, `struct hellcreek_port`, `struct hellcreek_port_hwtstamp`, `struct hellcreek_fdb_entry`, and devlink-region payload structs.
  Register and bitfield definitions cover switch control, VLAN/FDB, traffic gating, and PTP-adjacent control.
- Dependencies: DSA, workqueues, PTP clock kernel APIs, LED class, bitmap support, and platform data from `linux/platform_data/hirschmann-hellcreek.h`.
- Integration role: shared ABI between the core, PTP, and hardware timestamp modules.
- Risks:
  the macro `TR_EETCMD_EETSEC_MASK` uses `GEMASK(2, 0)` rather than `GENMASK(2, 0)`, a visible typo that is harmless only if never expanded.
  many register constants are raw halfword offsets; mixing base vs PTP base accessors would be easy when extending code.
- Study notes: understand the port numbering model here first: port 0 CPU, port 1 tunnel, user ports from 2 upward. That assumption shapes most logic in the C files.

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_hwtstamp.c`
- Purpose: hardware timestamping support for Hellcreek, including ethtool timestamp capabilities, per-port hwtstamp config, RX/TX timestamp workflow, and integration with the PTP worker loop.
- Important symbols/config:
  `hellcreek_port_hwtstamp_set/get()`, `hellcreek_port_txtstamp()`, `hellcreek_port_rxtstamp()`, `hellcreek_hwtstamp_work()`, and `hellcreek_hwtstamp_setup()`.
  State bits `HELLCREEK_HWTSTAMP_ENABLED` and `HELLCREEK_HWTSTAMP_TX_IN_PROGRESS` gate runtime behavior.
- Dependencies: PTP header parsing/classification, local PTP register helpers, per-port queues in `struct hellcreek_port_hwtstamp`, and the PTP clock auxiliary worker.
- Integration role: bridges packet-path DSA hooks with the PTP block. TX timestamps are polled asynchronously; RX timestamps are carried inline via PTP header reserved fields and post-processed later.
- Risks:
  TX timestamping is single in-flight per port (`tx_skb` plus state bit); concurrent timestampable sends on one port are dropped at the software gate.
  RX handling reuses `skb->cb` through `SKB_PTP_TYPE`, so any conflicting consumer of `cb` on this path would be problematic.
  timeout/error handling frees the stored TX skb and logs, but there is no retry beyond worker rescheduling while within timeout.
- Study notes: the key model is “hardware embeds or exposes nanoseconds only; software reconstructs full time via PTP seconds tracking.” Follow `port_txtstamp/rxtstamp -> ptp_schedule_worker -> hellcreek_hwtstamp_work()`.

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_hwtstamp.h`
- Purpose: declarations and timestamp-register definitions for Hellcreek hardware timestamping.
- Important symbols/config:
  RX/TX timestamp register offsets (`PR_TS_*`), status bits `PR_TS_STATUS_TS_AVAIL` / `PR_TS_STATUS_TS_LOST`, `SKB_PTP_TYPE`, and `TX_TSTAMP_TIMEOUT`.
- Dependencies: shared by `hellcreek_hwtstamp.c` and `hellcreek_ptp.c`, and depends on `hellcreek.h`.
- Integration role: small interface layer exposing timestamping entry points to the main driver and constants to the implementation.
- Risks:
  `SKB_PTP_TYPE` stores an `unsigned int` directly in `skb->cb`; that is common in drivers but implicitly claims `cb` ownership for this path.
  timeout comment says software “enounter” delays; minor typo only.
- Study notes: this header is short but clarifies the per-port register mapping: only user ports 2 and 3 have explicit timestamp register definitions in this visible subset.

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_ptp.c`
- Purpose: PTP clock implementation for Hellcreek, including clock read/set/adjust operations, overflow tracking, LED exposure, and clock registration.
- Important symbols/config:
  `hellcreek_ptp_read/write()`, `hellcreek_ptp_gettime_seconds()`, `hellcreek_ptp_gettimex()`, `hellcreek_ptp_settime()`, `hellcreek_ptp_adjfine()`, `hellcreek_ptp_adjtime()`, `hellcreek_ptp_setup()/free()`.
  `hellcreek_led_setup()` maps two internal status bits to LED class devices.
- Dependencies: PTP clock kernel APIs, delayed work, OF LED child parsing, local timestamp worker hook (`do_aux_work = hellcreek_hwtstamp_work`), and the private state in `struct hellcreek`.
- Integration role: provides the shared time base that both taprio scheduling and packet timestamp reconstruction rely on, and exposes the clock plus LEDs to the system.
- Risks:
  hardware seconds are only partially available, so software tracks overflow via `seconds` and `last_ts`; correctness depends on periodic overflow work and frequent enough reads.
  `hellcreek_led_setup()` assumes exactly two available LED child nodes and treats absence as an error.
  PTP drift/offset programming is hardware-specific and packed into repeated halfword writes; any sequencing bug would be subtle.
- Study notes: `__hellcreek_ptp_gettime()` is the core mental model. It converts a nanoseconds-only-ish hardware counter into a monotonically extended software clock.

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek_ptp.h`
- Purpose: PTP register definitions, timing constants, and helper macros for the Hellcreek PTP implementation.
- Important symbols/config:
  slow-adjust constants `MAX_NS_PER_STEP`, `MAX_SLOW_OFFSET_ADJ`, overflow cadence `HELLCREEK_OVERFLOW_PERIOD`, register offsets such as `PR_SETTINGS_C`, `PR_CLOCK_*`, and LED status bits.
  Container helpers `ptp_to_hellcreek`, `dw_overflow_to_hellcreek`, and `led_to_hellcreek`.
- Dependencies: included by both PTP and hwtstamp source files.
- Integration role: hardware contract for the PTP/timestamp subsystem.
- Risks: none beyond the general risk of tightly packed register programming constants; incorrect use would directly affect clock behavior.
- Study notes: combine this with `hellcreek_ptp.c` when tracing adjust/set/get flows.

## `sources/bpf-next/drivers/net/dsa/ks8995.c`
- Purpose: SPI DSA driver for Micrel/Kendin KS8995M, KSZ8864RMN, and KSZ8795-class switches, handling SPI register transport, chip identification/reset, minimal bridge/STP/MTU support, phylink CPU-port mode control, and DSA registration.
- Important symbols/config:
  `struct ks8995_chip_params` models per-variant SPI address format and register size.
  `create_spi_cmd()`, `ks8995_read()/write()`, `ks8995_get_revision()`, `ks8995_reset()`, `ks8995_change_mtu()`, and `ks8995_probe()` are the main entry points.
  `ks8995_ds_ops` is intentionally small: setup, bridge flags, STP state, MTU, port enable/disable, and phylink caps.
- Dependencies: SPI core, GPIO reset line, DSA/phylink/bridge APIs, and device ID / OF matching tables.
- Integration role: low-level transport and minimal control-plane support for these simple switches. It exposes just enough DSA behavior for bridge/STP/MTU and CPU-port phylink setup.
- Risks:
  tagging integration looks incomplete: comment says the switch uses a KS8995 tag protocol, but `ks8995_get_tag_protocol()` returns `DSA_TAG_PROTO_NONE`.
  many ops are stubs (`setup`, `port_enable`, `port_disable`, `mac_config`, `mac_link_down`), so visible support is partial.
  `ks8995_mac_link_up()` logs “100Mbit mode” even in the `SPEED_10` case while setting the 10BT bit; the debug string is misleading.
  chip-ID logic in `ks8995_get_revision()` is nontrivial and variant-specific; this is a likely bring-up/debug hotspot.
- Study notes: first understand the SPI framing difference between KS8995-family and KSZ8795-family chips. Then inspect the currently implemented control surfaces: CPU-port link mode, STP register mapping, and global MTU programming.
