## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_flower.c`
- Purpose: translates TC flower classifier rules and actions into Spectrum ACL rulesets/rules, including rule creation, destruction, stats, and template lifecycle.
- Important symbols: `mlxsw_sp_flower_parse()` is the central key/action parser; helper parsers cover metadata, IPv4/IPv6 addresses, ports, TCP flags, IP TOS/TTL, VLAN, and port ranges. `mlxsw_sp_flower_parse_actions()` maps `FLOW_ACTION_*` entries to ACL action builders such as `mlxsw_sp_acl_rulei_act_drop()`, `_jump()`, `_fwd()`, `_mangle()`, `_police()`, `_sample()`.
- Configuration and constraints: only a fixed dissector key set is accepted; TCP/UDP L4 keys require matching `ip_proto`; VLAN ID matching is blocked on egress; drop/redirect/mirror/sample/police combinations have explicit ordering and multiplicity limits; policers only support drop-on-exceed, limited conform actions, byte-rate policing, and power-of-two bursts.
- Dependencies: Linux TC/flow dissector APIs, `mlxsw_sp_acl_*` rule/ruleset APIs, port-range register allocator, policer code, and flow-block binding state. `mlxsw_sp_flower_mall_prio_check()` coordinates with matchall priorities from `spectrum_matchall.c`.
- Integration role: this is the switchdev offload boundary for flower filters, enforcing what hardware can represent before committing ACL rules.
- Risks: many failures are semantic `-EOPNOTSUPP` rejections, so behavior depends heavily on userspace rule shape; IPv6 mangling appears globally rejected via `rulei->ipv6_valid`; port-range registers and goto chain resolution introduce hidden resource dependencies.
- Study notes: follow the parse path in order: metadata/control/basic/VLAN/addresses/L4/action list, then read `mlxsw_sp_acl_rule_info` consumers to see how key elements and blockers are realized in hardware.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ipip.c`
- Purpose: implements IP-in-IP/GRE tunnel parameter extraction and hardware offload plumbing for Spectrum overlay loopback, nexthop, decap, ECN handling, and tunnel-change updates.
- Important symbols: `mlxsw_sp_ipip_netdev_parms{4,6}()`, `mlxsw_sp_ipip_netdev_saddr()`, `mlxsw_sp_ipip_can_offload_gre{4,6}()`, `mlxsw_sp_ipip_decap_config_gre{4,6}()`, `mlxsw_sp_ipip_nexthop_update_gre{4,6}()`, and ops tables `mlxsw_sp1_ipip_ops_arr[]` / `mlxsw_sp2_ipip_ops_arr[]`.
- Configuration and constraints: only GRE over IPv4/IPv6 is represented here; supported tunnel features are narrow: key flag optionally allowed, TTL/TOS must inherit in the specific Linux representation expected, and local/remote addresses must both be set. Linux-valid LWT/NBMA-style incomplete tunnels are explicitly not offloaded.
- Dependencies: Linux tunnel structs (`ip_tunnel`, `ip6_tnl`), Spectrum register writers (`RATR`, `RTDP`, `TIEEM`, `TIDEM`), IPv6 KVDL address management, and higher-level tunnel-entry update helpers declared elsewhere.
- Integration role: fills the per-tunnel `mlxsw_sp_ipip_ops` contract used by router/tunnel management code to build decap entries, adjacency objects, and overlay loopback RIFs.
- Risks: IPv6 remote address changes require KVDL index replacement with manual rollback; GRE4 remote-address set/unset are no-ops, so IPv4 uses direct address storage while IPv6 relies on address indirection; change handling differentiates tunnel/decap/nexthop updates, so stale hardware is possible if callers violate the intended update flow.
- Study notes: compare the `gre4` and `gre6` ops tables carefully; Spectrum-1 sets `double_rif_entry` for GRE6 while Spectrum-2 does not.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ipip.h`
- Purpose: public interface for Spectrum IPIP/GRE offload support.
- Important symbols: `enum mlxsw_sp_ipip_type`, `struct mlxsw_sp_ipip_parms`, `struct mlxsw_sp_ipip_entry`, and `struct mlxsw_sp_ipip_ops`.
- Configuration: `mlxsw_sp_ipip_ops` splits tunnel behavior into parameter extraction, nexthop update, offload eligibility, overlay loopback config, decap config, netdev change handling, and remote-address resource management.
- Dependencies: `spectrum_router.h` for L3/RIF types, Linux tunnel headers, and the implementation in `spectrum_ipip.c`.
- Integration role: this is the abstraction layer that lets different Spectrum generations or tunnel types provide distinct behavior behind a common tunnel manager.
- Risks: the header exposes ownership-sensitive callbacks like `rem_ip_addr_set/unset`; callers need strict pairing to avoid KVDL leaks for IPv6-backed tunnels.
- Study notes: the `double_rif_entry` and `inc_parsing_depth` flags are the key per-generation behavioral knobs to track downstream.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_kvdl.c`
- Purpose: thin synchronization wrapper around hardware KVD linear allocator operations.
- Important symbols: `struct mlxsw_sp_kvdl` stores ops, a mutex, and opaque private state; exported APIs are `mlxsw_sp_kvdl_init/fini/alloc/free/alloc_count_query`.
- Dependencies: device-specific `mlxsw_sp_kvdl_ops` supplied through `mlxsw_sp->kvdl_ops`; Linux mutex and allocation APIs.
- Integration role: central serialized allocator used by subsystems needing hardware indices, such as multicast router eRIF lists, NVE multicast records, IPv6 address pointers, and likely other switch tables.
- Risks: correctness depends almost entirely on backend ops; this layer only serializes access and manages backend private memory. Any backend mismatch between `alloc` and `free` semantics propagates globally.
- Study notes: this file is infrastructure; the useful next step is to trace each `MLXSW_SP_KVDL_ENTRY_TYPE_*` consumer to understand resource pressure.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_matchall.c`
- Purpose: offloads TC matchall rules for mirror and sample actions on bound ports/blocks.
- Important symbols: `mlxsw_sp_mall_replace()`, `mlxsw_sp_mall_destroy()`, `mlxsw_sp_mall_port_bind/unbind()`, `mlxsw_sp_mall_prio_get()`, plus generation-specific `mlxsw_sp{1,2}_mall_ops`.
- Configuration and constraints: only one action per rule; only chain 0; only non-mixed ingress/egress blocks; protocol must be `ETH_P_ALL`; supported actions are `FLOW_ACTION_MIRRED` and `FLOW_ACTION_SAMPLE`. Priority ordering is coordinated against flower rules so ingress matchall must stay before flower and egress after flower.
- Dependencies: flow block binding state, SPAN infrastructure, sample trigger configuration, mirror/sample register programming, and `mlxsw_sp_flower_prio_get()`.
- Integration role: represents the lower-complexity “matchall” class of TC offload, with per-port application and rollback across all block bindings.
- Risks: rollback is manual across already-bound ports; sample implementation differs by ASIC generation, so behavior and resource failure modes differ substantially. `kfree_rcu()` for mall entries implies asynchronous lifetime because sampled packets may still reference state.
- Study notes: compare Spectrum-1 sampling (`MPSC` rate register, ingress only) with Spectrum-2 sampling (SPAN-to-CPU session); the common block bookkeeping is shared.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr.c`
- Purpose: generic multicast routing control plane for Spectrum, managing multicast tables, VIF/RIF resolution, route lifecycle, action selection, stats polling, and interaction with backend route programming.
- Important symbols: `struct mlxsw_sp_mr`, `struct mlxsw_sp_mr_table`, `struct mlxsw_sp_mr_route`, `mlxsw_sp_mr_route_add/del()`, `mlxsw_sp_mr_vif_add/del()`, `mlxsw_sp_mr_rif_add/del()`, `mlxsw_sp_mr_table_create/destroy/flush()`, and periodic `mlxsw_sp_mr_stats_update()`.
- Route semantics: route action becomes `FORWARD`, `TRAP`, or `TRAP_AND_FORWARD` depending on ingress VIF validity, `(*,G)` ingress-in-egress rule, valid eVIF count, and presence of unresolved-but-existing eVIFs. IPv4 and IPv6 route-key generation and “regular VIF” rules differ.
- Dependencies: Linux multicast cache structs (`mfc_cache`, `mfc6_cache`, `mr_mfc`), RIF abstraction, backend `mlxsw_sp_mr_ops`, `rhashtable` for key lookup, and delayed work for stats refresh.
- Integration role: backend-independent multicast router core; the actual hardware programming is delegated via ops, with `spectrum_mr_tcam.c` being one implementation in this subset.
- Risks: route/VIF update logic has many partial rollback paths; route replacement keeps old `route_priv` while building a new logical route; MTU updates only ever lower `min_mtu` in-place, so recovery upward depends on full route rewrite elsewhere.
- Study notes: understand the two linked-list relationships first: route-to-VIF (`evif_list`, `ivif`) and VIF-to-route (`route_evif_list`, `route_ivif_list`). Most update complexity comes from keeping those live across RIF resolution changes.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr.h`
- Purpose: public API and backend contract for multicast routing.
- Important symbols: `enum mlxsw_sp_mr_route_action`, `struct mlxsw_sp_mr_route_key`, `struct mlxsw_sp_mr_route_info`, `struct mlxsw_sp_mr_route_params`, and `struct mlxsw_sp_mr_ops`.
- Configuration: backends must support create/update/stats/action change/MTU update/iRIF update/eRIF add-del/destroy plus global init/fini; route priority is passed in `mlxsw_sp_mr_route_params`.
- Dependencies: Linux mroute headers, Spectrum router and core headers.
- Integration role: allows one generic MR core to target different hardware programming strategies.
- Risks: API mixes create-time `priv` storage and per-route `route_priv`; backend implementers must respect ownership and update ordering assumed by `spectrum_mr.c`.
- Study notes: read this header together with `spectrum_mr.c` and `spectrum_mr_tcam.c`; it defines the exact boundary between policy and hardware encoding.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr_tcam.c`
- Purpose: TCAM/AFA-based backend implementing `mlxsw_sp_mr_ops` for multicast routing.
- Important symbols: `struct mlxsw_sp_mr_tcam_route`, eRIF list helpers (`mlxsw_sp_mr_erif_list_*`), AFA block builder `mlxsw_sp_mr_tcam_afa_block_create()`, and ops methods `mlxsw_sp_mr_tcam_route_create/update/destroy/...`.
- Hardware encoding: egress RIF lists are stored in KVDL-backed chained `RIGR2` register entries; actions are compiled into AFA blocks with a counter plus either trap, mcrouter forwarding, or trap-and-forward.
- Dependencies: `mlxsw_sp_kvdl_*`, flow counters, AFA block API, TCAM-specific `mlxsw_sp_mr_tcam_ops` supplied through `mlxsw_sp->mr_tcam_ops`, and `MC_ERIF_LIST_ENTRIES` core resource.
- Integration role: concrete hardware backend used by the generic MR core to realize multicast routes in Spectrum ACL/TCAM machinery.
- Risks: eRIF deletion and full route update rebuild side structures and action blocks eagerly; failures can leave old hardware intact but make resource churn expensive. `route_irif_update()` only accepts TRAP action, reflecting a backend assumption used by upper-layer resolve logic.
- Study notes: the eRIF sublist chain is the core hardware-specific concept here; understand its lifecycle before reading the route update paths.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr_tcam.h`
- Purpose: declares the TCAM multicast-router backend ops object.
- Important symbols: `extern const struct mlxsw_sp_mr_ops mlxsw_sp_mr_tcam_ops;`.
- Dependencies: Spectrum core and generic MR header.
- Integration role: tiny bridge header allowing the main driver to register the TCAM backend without exposing implementation internals.
- Risks: none in this file; all semantics live in the `.c`.
- Study notes: this header is purely for wiring.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve.c`
- Purpose: core network virtualization encapsulation management for Spectrum, covering global tunnel lifecycle, per-FID enable/disable, multicast flood lists, IPv6 remote-address maps, ECN/QoS register initialization, and per-port NVE setup.
- Important symbols: tunnel refcounting via `mlxsw_sp_nve_tunnel_init/fini()`, multicast flood list structures `mlxsw_sp_nve_mc_list` / `mlxsw_sp_nve_mc_record`, FID APIs `mlxsw_sp_nve_flood_ip_add/del()`, `mlxsw_sp_nve_fid_enable/disable()`, and IPv6 address map APIs `mlxsw_sp_nve_ipv6_addr_map_replace/del()`.
- Hardware encoding: NVE flood destinations are stored as KVDL-backed chained `TNUMT` records, with separate IPv4 and IPv6 entry handlers. IPv6 entries allocate per-address KVDL pointers; FID state stores the first-record KVDL index.
- Dependencies: KVDL allocator, IPv6 address KVDL helpers, FID/VNI APIs, register writers (`TNQCR`, `TNEEM`, `TNDEM`, `SFDF`, `TNQDR`), and per-type ops arrays populated with VXLAN handlers.
- Integration role: shared NVE manager above protocol-specific implementations, ensuring all active FIDs share a compatible global tunnel config and that flood/offload metadata stays synchronized with hardware.
- Risks: first-record KVDL index is a stable FID property, so deleting the head record requires record swapping logic; refcounted single global tunnel config means conflicting FID tunnel settings are rejected. Cleanup on disable touches flood lists, FDB flush, IPv6 maps, and global tunnel state in a fixed order.
- Study notes: the multicast flood list code is the most intricate part; follow add/delete around `mlxsw_sp_nve_mc_record_refresh()` and `mlxsw_sp_nve_fid_flood_index_set/clear()`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve.h`
- Purpose: declares core NVE state and per-encapsulation ops.
- Important symbols: `struct mlxsw_sp_nve_config`, `struct mlxsw_sp_nve`, and `struct mlxsw_sp_nve_ops`.
- Configuration: `mlxsw_sp_nve_config` captures tunnel-global settings such as type, TTL, learning enable, UDP destination port, flowlabel, underlay table/protocol/source IP. `struct mlxsw_sp_nve` tracks shared runtime state, resource caps, and active tunnel count.
- Dependencies: rhashtable support plus the broader Spectrum types from `spectrum.h`.
- Integration role: contract between the NVE core and specific tunnel types like VXLAN.
- Risks: shared `config` in `struct mlxsw_sp_nve` means the design assumes one compatible NVE tunnel configuration across all enabled FIDs.
- Study notes: the header explains why `mlxsw_sp_nve_fid_enable()` performs config conflict checks before allowing another NVE-backed FID.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve_vxlan.c`
- Purpose: VXLAN-specific implementation of `mlxsw_sp_nve_ops` for Spectrum-1 and Spectrum-2.
- Important symbols: offload validation `mlxsw_sp_nve_vxlan_can_offload()`, config extraction `mlxsw_sp_nve_vxlan_config()`, generation-specific init/fini/config writers, and exported ops `mlxsw_sp1_nve_vxlan_ops` / `mlxsw_sp2_nve_vxlan_ops`.
- Configuration and constraints: multicast remote IP, unspecified source IP, explicit local interface binding, non-default source-port ranges, TOS not set to inherit, inherited TTL, zero TTL, and nonzero flow label are rejected. IPv4 and IPv6 supported flags differ and are tightly checked.
- Dependencies: Linux VXLAN internals, switch register programming (`TNGCR`, `RTDP`, `TNPC`, `SPVTR`, `SPVID`), parsing-depth management, router decap promotion/demotion, and VXLAN FDB replay/offload-clear helpers.
- Integration role: converts Linux VXLAN netdevice configuration into the single global NVE tunnel configuration consumed by `spectrum_nve.c`.
- Risks: Spectrum-1 and Spectrum-2 initialize underlay attachment differently (`underlay_virtual_router` vs `underlay_rif`); error unwinds must reverse parsing depth, UDP destination-port parsing, config registers, and router state. Spectrum-1 additionally rejects 802.1ad bridges.
- Study notes: the two generation-specific init paths are structurally similar but program different underlay abstractions; compare `mlxsw_sp1_nve_vxlan_config_set()` and `mlxsw_sp2_nve_vxlan_config_set()`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_pgt.c`
- Purpose: manages PGT/SMID multicast port-group membership indices and per-index member ports.
- Important symbols: MID alloc/free APIs, range alloc/free APIs, `mlxsw_sp_pgt_entry_port_set()`, and internal `mlxsw_sp_pgt_entry` / `mlxsw_sp_pgt_entry_port`.
- Hardware encoding: each logical MID may own an `SMID2` entry whose member bitmap is updated one port at a time; `smpe_index_valid` controls whether SMPE metadata is programmed.
- Dependencies: IDR for MID tracking, `SMID2` register writes, core resource `PGT_SIZE`.
- Integration role: reusable multicast membership table used by higher-level multicast replication logic elsewhere in the driver.
- Risks: membership updates allocate and destroy per-MID objects lazily; repeated single-port writes imply many hardware transactions for large groups. Range allocation uses `idr_alloc_cyclic()` over a chosen base and must fully roll back on partial failure.
- Study notes: distinguish the two layers: MID namespace reservation (`idr` with NULL placeholders) versus actual `pgt_entry` objects created only when a port membership is first installed.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_policer.c`
- Purpose: policer resource management and hardware programming, currently focused on single-rate global policers.
- Important symbols: `mlxsw_sp_policer_add/del()`, `mlxsw_sp_policer_drops_counter_get()`, family registration, `mlxsw_sp_policer_single_rate_*` helpers, and generation-specific core ops `mlxsw_sp{1,2}_policer_core_ops`.
- Configuration and constraints: single-rate policers occupy the non-CPU slice of the global policer range; only byte-rate policing is accepted; burst must be power-of-two and within per-generation hardware bit limits; rate must fit `QPCR` bounds.
- Dependencies: IDR allocation, devlink resource/occupancy registration, `QPCR` register query/write, and `mlxsw_sp_policer_core_ops` for ASIC-specific burst-size bounds.
- Integration role: shared policer backend consumed by ACL/flower police actions and likely other QoS features requiring global policer indices.
- Risks: family registration loop assumes all entries in `mlxsw_sp_policer_family_arr[]` are valid for indices `0..MAX`; if the enum grows, this table must stay aligned. Resource occupancy and start/end bounds are runtime-derived, so missing core resources break the whole subsystem.
- Study notes: key unit conversions are `bytes/s -> kbps` and `burst bytes -> 512-bit exponent`; those define what userspace rates actually map to in hardware.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_port_range.c`
- Purpose: allocates, deduplicates, configures, and reference-counts ACL L4 port-range registers.
- Important symbols: `mlxsw_sp_port_range_reg_get/put()`, `mlxsw_sp_port_range_reg_configure()`, and `struct mlxsw_sp_port_range_core`.
- Hardware encoding: each configured range consumes one `PPRR` register slot and is later represented by a single bit in the ACL `l4_port_range` key element; both IPv4/IPv6 and TCP/UDP are enabled for the programmed range, with direction controlled by `range.source`.
- Dependencies: xarray allocator, devlink occupancy, `ACL_MAX_L4_PORT_RANGE` resource, and `PPRR` register programming.
- Integration role: auxiliary resource provider for flower port-range matches in `spectrum_flower.c`.
- Risks: lookup is linear over the xarray contents, which is fine only because hardware range count is small; destroy only drops software state, so hardware slot reuse relies on later overwrite rather than explicit clear.
- Study notes: this code is intentionally content-addressed by `(min,max,source)`, so repeated identical range matches share one hardware register.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ptp.c`
- Purpose: Precision Time Protocol support for Spectrum-1 and Spectrum-2+, including PHC registration, timestamp capture/delivery, hardware timestamp configuration, trap setup, port shaping, and PTP stats.
- Important symbols: Spectrum-1 clock/state (`mlxsw_sp1_ptp_clock_*`, `mlxsw_sp1_ptp_*`) versus Spectrum-2 clock/state (`mlxsw_sp2_ptp_clock_*`, `mlxsw_sp2_ptp_*`), packet parser `mlxsw_sp_ptp_parse()`, and global trap setup `mlxsw_sp_ptp_traps_set()`.
- Spectrum-1 model: timestamps and packets arrive separately and are matched in an `rhltable` keyed by `(port, message type, sequence id, domain, ingress)`; unmatched pieces are garbage-collected. The PHC is built on cyclecounter/timecounter over FRC reads, with overflow work and per-port shaper configuration for supported link speeds.
- Spectrum-2 model: CQE carries a condensed UTC timestamp, reconstructed from hardware UTC registers; per-port enable/disable is reference-counted at device scope, with one shared `kernel_hwtstamp_config`.
- Dependencies: Linux PTP core, timecounter/clocksource helpers, delayed work, raw packet PTP parsing/classification, multiple Spectrum registers (`MTUTC`, `MTPPS`, `MTPPPC`, `MTPCPC`, `MOGCR`, `QPSC`, `QEEC`, `MTPTPT`), and Rx/Tx packet paths.
- Integration role: bridges ASIC-specific timestamp transport to Linux PHC and SO_TIMESTAMPING interfaces; also exposes per-port stats on Spectrum-1.
- Risks: Spectrum-1 unmatched packet/timestamp matching is concurrency-sensitive and bounded only by GC timing and a hard collision-list length threshold; Spectrum-2 uses one global enable/config state, so mixed per-port policies are intentionally collapsed. Parsing-depth changes are tied to timestamp enablement on Spectrum-1.
- Study notes: treat Spectrum-1 and Spectrum-2 as separate designs sharing only the user-facing API. The most important internal difference is “match trapped packet to later FIFO timestamp” vs “timestamp already in CQE”.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ptp.h`
- Purpose: public PTP interface with `CONFIG_PTP_1588_CLOCK`-guarded real implementations and no-op / `-EOPNOTSUPP` fallbacks.
- Important symbols: declarations for clock init/fini, ptp init/fini, receive/transmit handlers, hwtstamp get/set, shaper work, timestamp info queries, and Spectrum-1 stats helpers.
- Dependencies: device/rhashtable headers and broader Spectrum types; fallback paths call generic Rx delivery or free SKBs.
- Integration role: isolates the rest of the driver from build-time PTP configuration, allowing callers to use a uniform API.
- Risks: callers must tolerate `NULL` clock/state and `-EOPNOTSUPP` when PTP is disabled in the kernel config.
- Study notes: the fallback inline behavior shows the non-PTP packet path expectations: Rx packets are passed through, Tx skbs are freed, and no timestamp work remains.
