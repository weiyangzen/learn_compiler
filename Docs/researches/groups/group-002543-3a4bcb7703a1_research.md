## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_devlink.c`
- Purpose: wires the Prestera switch into Linux `devlink` for device info, per-port registration, packet trap registration/reporting, and trap drop counters.
- Important symbols/config: `prestera_trap_groups_arr` defines generic trap groups with no policers; `prestera_trap_items_arr` is the driver’s trap table mapping devlink trap descriptors to firmware CPU codes; `prestera_dl_ops` exposes `.info_get`, trap init/action/counter callbacks. Trap metadata is fixed to `DEVLINK_TRAP_METADATA_TYPE_F_IN_PORT`.
- Dependencies: uses `devlink` core APIs plus `prestera_hw_cpu_code_counters_get()` for drop counters and `struct prestera_switch/port/device` from Prestera core headers.
- Integration role: `prestera_main.c` allocates devlink storage through `prestera_devlink_alloc()`, registers traps during switch init, registers each front-panel port with devlink, and later calls `prestera_devlink_trap_report()` when RX code paths decode a CPU code.
- Risks: trap action changes are rejected unconditionally (`-EOPNOTSUPP`), so devlink control is mostly introspective; trap lookup is linear by CPU code and trap ID; CPU code/trap table consistency is manual and easy to drift; `trap_data` lifetime assumes register/unregister symmetry.
- Study notes: driver-specific trap IDs start at `DEVLINK_TRAP_GENERIC_ID_MAX`; generic and driver-specific traps are mixed in one static array, so understanding CPU-code semantics requires tracking both devlink macros and hardware code assignments.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_devlink.h`
- Purpose: public interface for Prestera devlink integration.
- Important symbols: alloc/free/register/unregister helpers for switch lifetime, per-port devlink registration, trap report/register/unregister entry points.
- Dependencies: includes `prestera.h`, so callers are expected to work with core `struct prestera_switch` / `struct prestera_port`.
- Integration role: this header is the boundary used by `prestera_main.c` and likely RX/TX code to tie devlink into overall switch lifecycle.
- Risks: no visibility into `trap_data` internals here, so lifetime rules are implicit; misuse would be easy if call order diverges from `prestera_main.c`.
- Study notes: very small API surface; behavior is defined almost entirely by `prestera_devlink.c`.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_dsa.c`
- Purpose: parses and builds the 16-byte Prestera DSA tag used on packets to/from the CPU.
- Important symbols/config: word/field masks (`PRESTERA_DSA_W0_*`..`W3_*`) describe the wire layout; `prestera_dsa_parse()` only accepts `PRESTERA_DSA_CMD_TO_CPU` with all three extension bits set; `prestera_dsa_build()` emits a `FROM_CPU` tag.
- Dependencies: uses Linux bitfield helpers (`FIELD_GET`, `FIELD_PREP`) and endian conversion helpers.
- Integration role: this is ABI-relevant packet tooling for RX/TX paths, translating raw DSA headers into `struct prestera_dsa` fields (`vlan`, `hw_dev_num`, `port_num`, `cpu_code`).
- Risks: buffer casting assumes 4-byte aligned 16-byte input/output; parser is strict and returns `-EINVAL` for unsupported command/extensions; build path currently fills only device/port/extension fields, not VLAN or CPU-oriented metadata.
- Study notes: `hw_dev_num` and `vid` are reconstructed from split fields across words, so hardware format understanding depends on both low and high field fragments.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_dsa.h`
- Purpose: defines the DSA header abstraction consumed by parse/build helpers.
- Important symbols: `PRESTERA_DSA_HLEN` is 16 bytes; `enum prestera_dsa_cmd`; `struct prestera_dsa_vlan`; `struct prestera_dsa`.
- Dependencies: only Linux basic types.
- Integration role: stable internal representation for DSA-tagged packet metadata passed between hardware-facing RX/TX code and higher layers.
- Risks: no validation helpers here; callers must ensure buffers are at least `PRESTERA_DSA_HLEN`.
- Study notes: `cpu_code` is preserved in the parsed struct, which links directly to devlink trap reporting logic elsewhere.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_ethtool.c`
- Purpose: implements `ethtool_ops` for Prestera ports, covering driver info, link mode negotiation, FEC, stats, and autoneg restart.
- Important symbols/config: large static mapping tables `port_link_modes`, `port_fec_caps`, and `port_types` translate Prestera-specific mode enums to ethtool bitmaps and port/FEC semantics; `prestera_cnt_name` exposes hardware stats names derived from `struct prestera_port_stats`.
- Dependencies: core netdevice/ethtool APIs, `prestera_hw_*` getters/setters, `prestera_port_autoneg_set()`, `prestera_port_cfg_mac_read/write()`, and optional `phylink` passthrough when `port->phy_link` exists.
- Integration role: provides userspace management for port PHY/MAC configuration; it is attached in `prestera_main.c` as `dev->ethtool_ops = &prestera_ethtool_ops`.
- Risks: link mode/type translation is table-driven and can silently go stale if Prestera enums change; some setters mutate cached port state before/around hardware calls; unsupported combinations are rejected with mixed `-EINVAL`/`-EOPNOTSUPP`; remote capability fetch logs warnings but otherwise continues.
- Study notes: SFP/phylink ports bypass most custom logic; integral PHY ports use Prestera-specific PHY mode APIs. FEC setting is forbidden while autoneg is enabled.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_ethtool.h`
- Purpose: header exposing the ethtool operations object.
- Important symbols: `extern const struct ethtool_ops prestera_ethtool_ops`.
- Dependencies: includes `<linux/ethtool.h>` and forward-declares Prestera port types.
- Integration role: lets `prestera_main.c` bind the shared ethtool implementation to each netdevice.
- Risks: none in the header itself.
- Study notes: intentionally thin; all behavior lives in `prestera_ethtool.c`.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flow.c`
- Purpose: owns TC flow-block lifecycle for Prestera and dispatches classifier operations to flower or matchall backends.
- Important symbols/config: global `prestera_block_cb_list`; `prestera_flow_block` creation/destruction helpers; callback multiplexer `prestera_flow_block_cb()` handles `TC_SETUP_CLSFLOWER` and `TC_SETUP_CLSMATCHALL`; bind/unbind logic tracks per-port bindings and optional ACL ruleset binding.
- Dependencies: Linux flow block API plus Prestera ACL, flower, matchall, and SPAN modules.
- Integration role: `prestera_main.c` forwards `ndo_setup_tc(TC_SETUP_BLOCK)` here. A flow block may be shared across ports, with driver callbacks reference-counted by `flow_block_cb_*`.
- Risks: state spans shared blocks, per-port bindings, matchall mirror state, and ACL templates, so teardown ordering matters; `prestera_setup_flow_block_unbind()` destroys matchall state on any unbind, affecting the whole block; binding lookup is linear list traversal.
- Study notes: `ruleset_zero` is treated as the signal that a block is “bound” from ACL perspective; ingress/egress are split into distinct block instances via `port->ingress_flow_block` / `egress_flow_block`.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flow.h`
- Purpose: shared flow-block data structures and entry point for TC block setup.
- Important symbols: `struct prestera_flow_block_binding` tracks bound port and `span_id`; `struct prestera_flow_block` stores ACL ruleset, templates, matchall priority range, rule count, and ingress direction.
- Dependencies: includes `<net/flow_offload.h>` and forward-declares Prestera switch/port and ACL ruleset types.
- Integration role: internal contract between flow dispatch (`prestera_flow.c`) and classifier backends (`flower`, `matchall`, `span`, ACL code).
- Risks: structure fields like `ruleset_zero`, `rule_count`, and `mall` are shared mutable state without encapsulation.
- Study notes: the `mall` sub-struct is the only persistent matchall state here; flower template state lives in `template_list`.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flower.c`
- Purpose: translates TC flower rules/templates/stats requests into Prestera ACL rulesets and hardware actions.
- Important symbols/config: `prestera_flower_parse()` accepts a narrow dissector key set (meta/control/basic/eth/IPv4/IPv6/ICMP/ports/ports-range/VLAN); `prestera_flower_parse_actions()` supports `ACCEPT`, `DROP`, `TRAP`, `POLICE`, and forward-only `GOTO`; template support caches ruleset references in `prestera_flower_template`.
- Dependencies: Prestera ACL library, flow block state, matchall priority checks, Linux flow dissector/action APIs.
- Integration role: classifier backend used by `prestera_flow.c` for `TC_SETUP_CLSFLOWER`; creates/looks up rulesets per chain index, offloads them, and updates hardware stats through ACL counters.
- Risks: IPv6 dissector key is nominally allowed in the `used_keys` mask, but the visible parser only populates IPv4 address matches; mixed/higher-order action combinations are limited; action stats require specific HW stats modes; ruleset/template reference management is easy to leak or mismatch.
- Study notes: meta ingress-ifindex matching is translated into internal `SYS_PORT` and `SYS_DEV` ACL keys, so offload is tightly coupled to Prestera hardware key layout. Priority ordering is constrained relative to matchall rules.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flower.h`
- Purpose: header for flower classifier backend.
- Important symbols: replace/destroy/stats/template create/destroy helpers and `prestera_flower_prio_get()`.
- Dependencies: `struct flow_cls_offload` via `<net/pkt_cls.h>` and forward-declared `struct prestera_flow_block`.
- Integration role: called from flow-block dispatcher and matchall priority coordination code.
- Risks: none in the header itself.
- Study notes: exposed API makes template cleanup explicit, which matters because flow-block destruction must release cached ruleset references.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_hw.c`
- Purpose: core firmware command/event transport layer above `prestera_device->send_req`, defining the wire protocol structs, command IDs, event parsing, and most hardware-facing switch/port/router/ACL/SPAN/counter/LAG/MDB operations.
- Important symbols/config: `enum prestera_cmd_type_t` enumerates firmware commands; dozens of packed message structs define request/response ABI; `prestera_hw_build_tests()` enforces struct sizes with `BUILD_BUG_ON`; `prestera_cmd_ret()` / `prestera_cmd()` centralize request/ACK handling; event parser table `fw_event_parsers[]` currently handles port and FDB events.
- Dependencies: almost every higher-level Prestera subsystem depends on this file; includes ACL/counter/router headers and core Linux networking helpers.
- Integration role: this is the driver’s firmware ABI boundary. Higher layers call small wrappers like `prestera_hw_port_phy_mode_set()`, `prestera_hw_vtcam_rule_add()`, `prestera_hw_counter_*()`, `prestera_hw_rif_create()`, etc., while switch init installs event and packet receive callbacks into `struct prestera_device`.
- Risks: ABI coupling is extremely strict; any struct layout drift breaks firmware compatibility. Many request structs rely on zero-initialization or implicit padding. Event handler registration uses one handler per type and ignores the `fn` parameter on unregister lookup. Some functions use static buffers (`prestera_hw_nhgrp_blk_get()` response), which are not obviously concurrency-safe.
- Study notes: size assertions are high-value reading because they reveal exact firmware message contracts. Endianness handling is consistent and pervasive. This file also exposes the supported hardware concepts: vTCAM ACL, flood domains/MDB, policers, router RIF/VR/LPM/NH, CPU-code counters.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_hw.h`
- Purpose: public hardware API and enum catalog for the Prestera firmware-facing layer.
- Important symbols/config: enumerates accept-frame types, FDB flush modes, MAC/link/FEC/port types, STP states, policer types, CPU-code counter types, vTCAM direction, and counter clients; declares all `prestera_hw_*` entry points.
- Dependencies: includes Linux types and `prestera_acl.h`; forward-declares many Prestera core structs.
- Integration role: central contract used across main, devlink, ethtool, router, ACL, and other subsystems to talk to firmware without exposing message layouts.
- Risks: header declares functions like `prestera_hw_port_mtu_get()` / `prestera_hw_port_mac_get()` that are not implemented in the visible `.c` chunk, so completeness depends on unseen code or dead declarations.
- Study notes: the enum values are consumed directly by table-driven code in `prestera_ethtool.c` and message constructors in `prestera_hw.c`, so they are part of the internal ABI.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_main.c`
- Purpose: main switch driver orchestration: switch init/fini, netdevice creation/destruction, per-port open/close/MAC/MTU/stats operations, phylink/SFP binding, event handling, LAG management, flood domain/MDB helpers, and module init.
- Important symbols/config: workqueues `prestera_wq`/`prestera_owq`; netdevice ops `prestera_netdev_ops`; periodic stats refresh via `PRESTERA_STATS_DELAY_MS`; switch init stack wires router, switchdev, RX/TX, event handlers, counters, ACL, SPAN, devlink traps, LAGs, then ports.
- Dependencies: depends broadly on hardware API plus router/ACL/span/rxtx/devlink/ethtool/counter/switchdev modules, Linux notifier/phylink/of APIs, and netdevice core.
- Integration role: this is the top-level driver runtime above the PCI transport. `prestera_device_register()` allocates a devlink-backed switch object, initializes all subsystems, then exposes per-port netdevices. `prestera_device_unregister()` unwinds the full stack.
- Risks: error unwinding is long and order-sensitive; port creation uses `port->caps.transceiver` before `prestera_hw_port_cap_get()` populates `caps`, which is a visible initialization-order hazard; LAG create path appears to set `lag->dev` but not `lag->lag_id` there, relying on prior initialization in `prestera_lag_init()`; several phylink callbacks are stubs.
- Study notes: link state is cached in `port->state_mac` and refreshed from firmware port events, not by synchronous reads alone. SFP ports use phylink PCS callbacks; integral PHY ports program Prestera PHY mode directly. The port MAC validity rule requires the first five bytes to match the switch base MAC.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_matchall.c`
- Purpose: handles TC `matchall` offload, specifically mirror-to-port via Prestera SPAN.
- Important symbols/config: `prestera_mall_replace()` only accepts a single `FLOW_ACTION_MIRRED` action on `ETH_P_ALL`, validated for Prestera destination ports and chain-0 offload eligibility; block-local `mall.prio_min/max/bound` tracks installed rule ordering.
- Dependencies: flow block state, flower priority query (`prestera_flower_prio_get()`), SPAN rule add/delete helpers, Linux `tc_cls_matchall_offload`.
- Integration role: classifier backend invoked from `prestera_flow.c`; programs mirror/span behavior for every bound port in the shared flow block.
- Risks: only one narrow matchall form is supported; replace installs SPAN on all bindings and manually rolls back on partial failure; any unbind path in `prestera_flow.c` destroys the block’s matchall state globally.
- Study notes: priority checks are asymmetric with flower depending on ingress vs egress, preserving a hardware-imposed ordering between mirror rules and ACL/classifier rules.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_matchall.h`
- Purpose: header for matchall backend.
- Important symbols: replace/destroy helpers and priority query.
- Dependencies: `struct tc_cls_matchall_offload` via `<net/pkt_cls.h>` and forward-declared flow block type.
- Integration role: used by flow dispatch and flower priority arbitration.
- Risks: none in the header itself.
- Study notes: API surface shows this backend is stateful enough to need explicit destroy and priority tracking, not just stateless action translation.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_pci.c`
- Purpose: PCI transport driver that loads firmware, maps BARs, manages firmware command/event queues, handles IRQs, and instantiates the generic Prestera device.
- Important symbols/config: supported firmware versions `4.1` with fallback to `4.0`; firmware paths differ for some ARM64-targeted device IDs; firmware loader registers and runtime queue registers are described via `struct prestera_ldr_regs` / `struct prestera_fw_regs`; MSI is used with a single IRQ vector.
- Dependencies: PCI core, firmware loader, I/O polling, circular buffer helpers, and the generic Prestera device API from `prestera.h`.
- Integration role: lowest visible platform layer. `prestera_pci_probe()` sets up MMIO, loads/starts firmware, configures command/event queues, requests IRQ, then calls `prestera_device_register(&fw->dev)`. Firmware callbacks feed into higher-layer `recv_msg` / `recv_pkt`.
- Risks: firmware/driver compatibility is version-gated and hard-coded; queue operations assume power-of-two ring sizes for `CIRC_*`; event work disables FW event delivery while draining queues; loader send path writes 32-bit chunks from a byte buffer with type-punning/alignment assumptions.
- Study notes: BAR usage is device-specific: some devices split BAR2 for firmware and PP registers, others use BAR4 for PP. `prestera_fw_cmd_send()` serializes per queue with mutexes and uses an in-band request/reply mailbox rather than DMA descriptors.

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_router.c`
- Purpose: router control-plane integration between kernel FIB/neighbour state and Prestera hardware LPM/nexthop objects, with notifier-driven synchronization and a periodic hardware-state probe loop.
- Important symbols/config: arbiter caches `prestera_kern_neigh_cache` and `prestera_kern_fib_cache` in rhashtables; helpers classify routes as direct vs nexthop for IPv4/IPv6, compute hardware offload/trap/drop intent, and map kernel objects to Prestera `fib_key`, RIF, and nexthop-group keys; `PRESTERA_NH_PROBE_INTERVAL` drives periodic reconciliation.
- Dependencies: Linux inet/fib/neighbour/netevent/notifier infrastructure plus Prestera router hardware layer (`prestera_router_hw.h`) and core helpers like `prestera_fib_node_*`, `prestera_nh_neigh_*`, `prestera_rif_entry_*`.
- Integration role: initialized early in switch bring-up from `prestera_main.c`; registers inetaddr validators, inetaddr notifier, netevent notifier, and FIB notifier, then translates kernel routing/neighbour changes into hardware state and offload flags.
- Risks: code is complex and heavily stateful; IPv6 support is partial in visible logic; route overlap handling is heuristic and explicitly marked TODO for kernel rules/table walking; many paths hold/release kernel refs manually; workqueue-driven notifier processing must stay consistent with RTNL locking and cache destruction.
- Study notes: direct `/32` IPv4 routes are intentionally represented as nexthops to avoid conflict between trap LPM entries and neighbour resolution. Offload feedback is bidirectional: kernel events update hardware, and periodic hardware nexthop state updates can trigger kernel neighbour probes/offload flags.
