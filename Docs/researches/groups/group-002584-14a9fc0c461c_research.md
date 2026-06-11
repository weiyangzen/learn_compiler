## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.h`
- Purpose: declares the Spectrum router subsystem state (`struct mlxsw_sp_router`) and the public router/SPAN-facing helpers for RIFs, neighbors, nexthops, IP-in-IP, and bridge/LAG replay hooks.
- Important symbols: `mlxsw_sp_router_nve_decap` stores underlay decap match state; `MLXSW_SP_ROUTER_GENALLOC_OFFSET` avoids `gen_pool_alloc()` failure ambiguity; `struct mlxsw_sp_router` aggregates hash tables, LPM trees, delayed works, notifier blocks, decap config, adjacency-group metadata, and a global `lock`.
- Dependencies: tightly coupled to `spectrum.h` and `reg.h`, plus many opaque types declared elsewhere (`mlxsw_sp_rif`, `mlxsw_sp_nexthop`, `mlxsw_sp_ipip_entry`, `net_device`, notifier infrastructure).
- Integration role: this header is the contract consumed by switching/bridging/SPAN code. In this subset, `spectrum_span.c/.h` use `union mlxsw_sp_l3addr` and `mlxsw_sp_l3addr_eq()`, and `spectrum_switchdev.c` calls bridge/LAG replay and bridge VLAN router hooks declared here.
- Risks: the public surface is large and stateful; delayed work, notifier callbacks, atomic counters, and shared lists imply significant lifetime and locking sensitivity. `memcmp()`-based `mlxsw_sp_l3addr_eq()` assumes the full union is initialized consistently.
- Study notes: map the ownership model around `rifs`, neighbor/nexthop hash tables, and delayed works before tracing callers; the declarations suggest router code is a central dependency for both control-plane replay and tunnel offload eligibility.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_span.c`
- Purpose: implements SPAN/mirroring session management, destination resolution/offload, trigger binding, analyzer port tracking, and ASIC-generation-specific behavior for Spectrum.
- Important symbols: `struct mlxsw_sp_span` owns all SPAN entries, analyzed-port refs, trigger entries, and policer-base state; `mlxsw_sp_span_entry_ops` instances handle CPU, physical port, GRE TAP v4/v6, VLAN, and NOP backends; `mlxsw_sp_span_trigger_ops` handles per-port vs global triggers.
- Dependencies: kernel bridge/VLAN/LAG/neigh/tunnel APIs; `spectrum_ipip.h`, `spectrum_span.h`, `spectrum_switchdev.h`; hardware programming via `MLXSW_REG(mpat/mpar/mpagr/momte/mogcr)` register pack/write/query helpers.
- Integration role: allocates mirror “agents” (`mlxsw_sp_span_agent_get/put`), binds them to triggers (`mlxsw_sp_span_agent_bind/unbind`), and reacts to topology/FDB/bridge changes through `mlxsw_sp_span_respin()`. `spectrum_switchdev.c` explicitly schedules respins after bridge/FDB events.
- Risks: offloadability is dynamic and topology-dependent; `respin_work` uses `memcmp()` over `struct mlxsw_sp_span_parms`, so padding/initialization must stay disciplined. Many paths degrade silently to unoffloaded (`dest_port = NULL`) rather than fail hard. Policer base handling depends on shared reference counting and hardware even-ID alignment.
- Study notes: follow the destination resolution path in `mlxsw_sp_span_entry_tunnel_parms_common()` for bridge/VLAN/LAG recursion; compare `mlxsw_sp1_*` vs `mlxsw_sp2_*` tables to see hardware generation capability differences, especially CPU mirroring and global triggers.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_span.h`
- Purpose: declares the public SPAN ABI used by other Spectrum modules.
- Important symbols: `enum mlxsw_sp_span_session_id` maps mirror sessions to `MLXSW_TRAP_ID_MIRROR_SESSION<i>` trap IDs; `struct mlxsw_sp_span_parms` is the resolved hardware programming payload; `enum mlxsw_sp_span_trigger` and `struct mlxsw_sp_span_trigger_parms` define binding semantics; `struct mlxsw_sp_span_entry` models a shared mirror agent with refcount.
- Dependencies: includes `spectrum_router.h` for `union mlxsw_sp_l3addr`; depends on `net_device`, `refcount_t`, and opaque `mlxsw_sp`/`mlxsw_sp_port`.
- Integration role: used by switchdev and trap/sampling paths to allocate mirror agents, mark analyzed ports, and enable per-port/global triggers.
- Risks: `dest_port == NULL` is overloaded to mean “valid software-only mirror”; callers must distinguish that from outright failure.
- Study notes: read this header first when navigating `spectrum_span.c`; it defines the stable concepts before ASIC-specific implementation details appear.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_switchdev.c`
- Purpose: implements Spectrum bridge/switchdev integration: bridge device/port lifecycle, VLAN/FID mapping, multicast MDB offload, VXLAN bridge integration, FDB learning/notification handling, and switchdev notifier plumbing.
- Important symbols: `struct mlxsw_sp_bridge`, `mlxsw_sp_bridge_device`, `mlxsw_sp_bridge_port`, and `mlxsw_sp_bridge_vlan` form the in-memory bridge model; `mlxsw_sp_bridge_ops` abstracts 802.1Q, 802.1D, and 802.1ad behavior; `mlxsw_sp_switchdev_event_work` defers notifier work under RTNL.
- Dependencies: Linux switchdev, bridge, VLAN, VXLAN, rhashtable, workqueue APIs; Spectrum FID/router/NVE/SPAN helpers; register writes via `sfd`, `sfdf`, `sfdat` and others.
- Integration role: this is the control-plane glue between Linux bridge/VXLAN events and hardware tables. It also drives SPAN respin after bridge/FDB/object/attribute changes so mirror destinations stay valid as topology changes.
- Risks: many multi-step update paths have manual rollback logic; failures mid-join can leave subtle state unless every unwind path stays correct. MDB handling mixes refcounts and “mrouter” shadow membership, so the entry-removal predicates are easy to misread. FDB notification processing intentionally deletes hardware entries it cannot map, which is safe operationally but can hide root-cause mapping bugs.
- Study notes: split reading into subsystems: bridge device/port lifecycle, VLAN/FID membership, MDB logic, FDB notification pump, VXLAN-specific switchdev handling. The three `bridge_ops` variants are the key abstraction boundary.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_switchdev.h`
- Purpose: minimal header exposing bridge-port lookup and STP-state access to other mlxsw Spectrum code.
- Important symbols: `mlxsw_sp_bridge_port_find()` and `mlxsw_sp_bridge_port_stp_state()`.
- Dependencies: only `linux/netdevice.h` plus opaque bridge structs.
- Integration role: `spectrum_span.c` uses these helpers when resolving mirrored tunnel destinations through bridge forwarding and when checking whether the resolved egress is forwarding.
- Risks: extremely narrow API, but it exposes internal bridge-port objects by pointer, so lifetime assumptions matter.
- Study notes: this header is intentionally tiny; most bridge semantics live privately in `spectrum_switchdev.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_trap.c`
- Purpose: implements Spectrum devlink trap registration, trap-group/policer management, listener registration, and packet receive handlers for drops, exceptions, protocol control packets, and sampling.
- Important symbols: `mlxsw_sp_trap_policer_item`, `mlxsw_sp_trap_group_item`, `mlxsw_sp_trap_item`; listener callbacks such as `mlxsw_sp_rx_drop_listener()`, `mlxsw_sp_rx_no_mark_listener()`, and sampling handlers; large static trap/group/policer tables built with macros like `MLXSW_SP_TRAP_*` and `MLXSW_SP_RXL_*`.
- Dependencies: devlink trap API, `mlxsw_core` listener/trap machinery, register programming (`qpcr`, `htgt`), psample, ACL cookie lookup, PTP receive path, and sampling configuration lookups.
- Integration role: bridges hardware trap IDs and mirror reasons to Linux devlink traps and listeners. Also exposes trap action/group/policer callbacks used by core/devlink operations and provides ASIC-specific trap extensions for Spectrum-1 vs Spectrum-2.
- Risks: registration/unregistration paths assume listener arrays are sparse-but-ordered; partial registration failure in `mlxsw_sp_trap_init()` does not unwind already-registered listeners in this function, so caller expectations matter. Policer/group binding logic depends on runtime allocation of hardware policer IDs and fixed-policer constraints.
- Study notes: read the macro-expanded tables as data, not code. The most useful navigation path is trap item -> listener callback -> register group/policer init path.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_trap.h`
- Purpose: declares trap subsystem storage and ASIC hook points.
- Important symbols: `struct mlxsw_sp_trap` owns dynamic arrays of registered policers/groups/traps, the thin-policer hardware ID, and the policer-usage bitmap; `struct mlxsw_sp_trap_ops` provides ASIC-specific group/trap table extension callbacks.
- Dependencies: devlink, list support, opaque trap item/group/policer structs defined privately in the `.c` file.
- Integration role: lets per-ASIC code select `mlxsw_sp1_trap_ops` or `mlxsw_sp2_trap_ops`, which `spectrum_trap.c` uses to concatenate common and ASIC-specific tables.
- Risks: uses a flexible bitmap tail (`policers_usage[]`), so allocation sizing elsewhere must match `max_policers`.
- Study notes: this file shows the subsystem’s memory layout but not allocation; pair it with `mlxsw_sp_trap_policer_items_arr_init()` and friends.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/trap.h`
- Purpose: shared trap-ID catalog for Mellanox mlxsw hardware, covering packet traps and event traps.
- Important symbols: `MLXSW_TRAP_ID_*` values enumerate hardware trap encodings, including discard reasons, protocol/control packets, ACL traps, and mirror sessions; `enum mlxsw_event_trap_id` covers asynchronous hardware/FW event IDs.
- Dependencies: none beyond standard C preprocessor usage; designed for inclusion by driver/core code and macro-generated listener tables.
- Integration role: `spectrum_trap.c` macro tables reference these numeric IDs indirectly via `MLXSW_RXL*` helpers and session ID comments in `spectrum_span.h` depend on `MLXSW_TRAP_ID_MIRROR_SESSION0..7`.
- Risks: this is ABI-like hardware numbering; accidental renumbering would break listener registration and control-plane mapping.
- Study notes: useful as a lookup table when decoding trap tables or hardware notifications; packet trap IDs and event trap IDs are separate namespaces in the same header.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/txheader.h`
- Purpose: defines the mlxsw transmit-header bitfield layout and related constants for CPU-to-switch packet injection.
- Important symbols: `MLXSW_ITEM32(tx, hdr, ...)` field definitions describe version, control/data mode, protocol, router/FID validity, switch partition, control traffic class, destination port/MID, FID, and packet type. Constants include `MLXSW_TXHDR_LEN`, version/protocol/type enums, and class IDs.
- Dependencies: relies on `MLXSW_ITEM32` macro infrastructure from elsewhere; no standalone code here.
- Integration role: serves as binary-tooling/ABI documentation for code that builds TX headers for control or data packets.
- Risks: this is hardware wire-format documentation embedded as macros; field offsets and semantics are fixed and mistakes are hard to detect at compile time.
- Study notes: comments are the main value here; treat this header as the authoritative bitfield map for any packet injection path.

## `sources/bpf-next/drivers/net/ethernet/meta/Kconfig`
- Purpose: introduces the Meta vendor menu and the `FBNIC` driver configuration option.
- Important symbols/configuration: `NET_VENDOR_META` gates Meta NIC questions; `FBNIC` is tristate with platform constraints (`64BIT || COMPILE_TEST`, `!S390`, `MAX_SKB_FRAGS < 22`, `PCI_MSI`, `PTP_1588_CLOCK_OPTIONAL`) and selects `NET_DEVLINK`, `PAGE_POOL`, `PCS_XPCS`, `PHYLINK`, `PLDMFW`.
- Dependencies: Kconfig-level dependencies show the driver expects MSI-X, PTP support hooks, devlink, phylink, and PLDM firmware support.
- Integration role: build-time entry point for the Meta host NIC subtree.
- Risks: `MAX_SKB_FRAGS < 22` is an unusual hard dependency and can silently make the driver unavailable in some configs.
- Study notes: this file is the quickest way to understand the driver’s platform assumptions before reading code.

## `sources/bpf-next/drivers/net/ethernet/meta/Makefile`
- Purpose: hooks the Meta Ethernet subtree into kernel builds.
- Important symbols/configuration: `obj-$(CONFIG_FBNIC) += fbnic/`.
- Dependencies: depends entirely on `CONFIG_FBNIC`.
- Integration role: delegates actual object composition to the `fbnic/` subdirectory.
- Risks: none beyond normal Kbuild gating.
- Study notes: useful only for confirming the subtree boundary.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/Makefile`
- Purpose: defines the `fbnic` composite object and its constituent compilation units.
- Important symbols/configuration: `fbnic-y := ...` lists CSR/debugfs/devlink/ethtool/firmware/logging/stats/hwmon/IRQ/MAC/netdev/PCI/phylink/RPC/MDIO/PTP/TLV/TXRX modules.
- Dependencies: controlled by `CONFIG_FBNIC`; module name is `fbnic.o`.
- Integration role: reveals subsystem decomposition of the Meta driver without needing the rest of the sources.
- Risks: ordering is mostly informational, but missing object entries here would silently exclude functionality from the build.
- Study notes: this list is a good roadmap for codebase exploration; `fbnic_csr.c` and `fbnic.h` align with this modular split.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic.h`
- Purpose: central public header for the Meta `fbnic` driver, defining the device state struct, MMIO helpers, IRQ/service/PTP state, cached TCAM/programming state, and subsystem prototypes.
- Important symbols: `struct fbnic_dev` is the core runtime object; it holds BAR mappings (`uc_addr0/uc_addr4`), firmware mailbox/completion state, IRQ naming, heartbeat tracking, local TCAM/IP tables, queue counts, PTP state, stats, firmware log, MDIO bus, and power-save timeout. Inline helpers include `fbnic_present()`, `fbnic_wr32()`, `fbnic_rmw32()`, and firmware access wrappers.
- Dependencies: pulls in multiple fbnic sub-headers (`fbnic_csr.h`, `fbnic_fw.h`, `fbnic_fw_log.h`, `fbnic_hw_stats.h`, `fbnic_mac.h`, `fbnic_rpc.h`) plus Linux interrupt/PTP/workqueue/IO headers.
- Integration role: shared contract across essentially all `fbnic_*` compilation units named in the Makefile. It exposes allocation/devlink/IRQ/debug/PTP/MDIO/CSR APIs and common constants such as `FBNIC_MAX_NAPI_VECTORS`.
- Risks: `struct fbnic_dev` is broad and mutable; several fields are protected by specific locks (`fw_tx_lock`, `time_lock`) while others rely on READ/WRITE_ONCE style access. Cached hardware tables imply coherence risks if code bypasses the cache.
- Study notes: treat this as the structural map of the driver. The comments around lock coverage and the cached TCAM arrays are especially important for later concurrency review.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_csr.c`
- Purpose: implements CSR dump sizing/export and register self-test logic for the Meta NIC.
- Important symbols: `fbnic_csr_sects[]` enumerates dumpable CSR sections; `fbnic_csr_get_regs_rpc_ram()` special-cases non-linear RPC RAM dumps; `fbnic_csr_get_regs()` emits a versioned register dump; `pattern_test[]` and `fbnic_csr_regs_test()` implement a writable-bit/pattern self-test over queue registers.
- Dependencies: `fbnic.h` for MMIO helpers and CSR constants/macros like `FBNIC_CSR_START_*`, `FBNIC_QUEUE_*`, `rd32/wr32`.
- Integration role: likely supports ethtool/debug/self-test paths and any diagnostic register collection facility. The self-test assumes the interface is offline and hardware will be reset afterward.
- Risks: the dump format is versioned only by a hardcoded `regs_version = 1u`; any consumer must stay aligned. The self-test writes real hardware registers and relies on comments, not enforcement, for the “interface offline/reset after test” precondition.
- Study notes: the RPC RAM dump is the main special case; everything else is linear section dumping. For diagnostics work, pair `fbnic_csr_regs_len()` with `fbnic_csr_get_regs()` to understand the serialized layout.
