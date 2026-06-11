## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_mps.c`
- Purpose: maintains a software reference table for MPS MAC filter entries so multiple users can share the same hardware MAC filter index and only free it when the last reference disappears.
- Important symbols: `cxgb4_mps_ref_inc()` allocates or bumps `struct mps_entries_ref`; `cxgb4_mps_ref_dec_by_mac()` drops by `(addr, mask)` and returns `-EBUSY` when other users remain; `cxgb4_alloc_mac_filt()` and `cxgb4_free_mac_filt()` wrap `t4_alloc_mac_filt()` / `t4_free_mac_filt()` with refcount tracking; `cxgb4_update_mac_filt()` increments after `cxgb4_change_mac()`.
- Dependencies: adapter-local `mps_ref` list and `mps_ref_lock`; Linux `refcount_t`, list helpers, `ether_addr_equal/copy`; firmware-facing MAC filter helpers from `cxgb4.h`.
- Integration role: this is the guardrail between higher-level MAC programming and finite hardware TCAM/MPS entries; init/cleanup are via `cxgb4_init_mps_ref_entries()` and `cxgb4_free_mps_ref_entries()`.
- Risks: `cxgb4_free_mac_filt()` reports `naddr` rather than actual freed count; allocation rollback frees all requested addresses, so partial success depends on ref logic staying consistent; matching defaults `mask` to all-ones locally, so callers must be consistent about masked vs unmasked entries.
- Study notes: track the dual keying asymmetry carefully: increment is by hardware `idx`, decrement is by `(MAC, mask)`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_ptp.c`
- Purpose: implements PTP/PHC support for Chelsio T5/T6, including packet classification, firmware mailbox programming, PHC registration, and TX timestamp extraction.
- Important symbols: `cxgb4_ptp_is_ptp_tx()/rx()` identify event packets; `cxgb4_ptp_read_hwstamp()` reads `MAC_PORT_TX_TS_VAL_{LO,HI}` into `adapter->ptp_tx_skb`; `cxgb4_ptprx_timestamping()`, `cxgb4_ptp_txtype()`, and `cxgb4_ptp_redirect_rx_packet()` send `FW_PTP_CMD`; PHC ops are `cxgb4_ptp_adjfine`, `cxgb4_ptp_adjtime`, `cxgb4_ptp_gettime`, `cxgb4_ptp_settime`, `cxgb4_ptp_enable`.
- Dependencies: Linux PTP core (`ptp_clock_kernel.h`), skb timestamp helpers, Chelsio firmware command layout (`fw_ptp_cmd`), register accessors `t4_read_reg()` / mailbox `t4_wr_mbox()`.
- Integration role: bridges netdev TX/RX timestamp paths and the kernel PTP clock interface; `cxgb4_ptp_init()` registers the PHC and seeds it from `ktime_get_real()`, `cxgb4_ptp_stop()` tears it down.
- Risks: `cxgb4_ptp_read_hwstamp()` assumes `adapter->ptp_tx_skb` is valid and serialized elsewhere; RX detection only inspects UDP ports and does not validate full packet structure; time adjustment thresholds split between coarse and fine firmware commands, so command semantics matter for large deltas.
- Study notes: the actual hardware clock is read/written entirely through firmware/register ABI, not Linux cyclecounter/timecounter helpers.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_ptp.h`
- Purpose: public constants and small helpers for cxgb4 PTP support.
- Important symbols/config: `MAX_PTP_FREQ_ADJ`, `PTP_CLOCK_MAX_ADJTIME`, packet bounds `PTP_MIN_LENGTH`, `PTP_IN_TRANSMIT_PACKET_MAXNUM`, UDP port `PTP_EVENT_PORT`; `enum ptp_rx_filter_mode`; inline TX flag helpers `cxgb4_xmit_with_hwtstamp()` and `cxgb4_xmit_hwtstamp_pending()`.
- Dependencies: `struct sk_buff`, `struct net_device`, forward decls for `adapter` and `port_info`.
- Integration role: declares the PTP control surface used by the main driver and TX/RX paths.
- Risks: header exposes raw size/port heuristics that packet classification in `.c` relies on; if firmware/hardware semantics change these constants must stay aligned.
- Study notes: useful starting point for understanding which capabilities are supported at all: only basic TX/RX timestamping and PHC ops are exposed.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_flower.c`
- Purpose: translates `tc flower` matches/actions into Chelsio hardware filter specifications, manages rule lifecycle, and maintains hardware stats polling for installed flower rules.
- Important symbols: `pedits[]` maps pedit offsets into `struct ch_filter_specification`; `cxgb4_natmode_config_array[]` translates edited NAT tuple fields into supported HW NAT modes; `cxgb4_process_flow_match()` fills match fields; `cxgb4_validate_flow_match()` and `cxgb4_validate_flow_actions()` reject unsupported keys/actions; `cxgb4_flow_rule_replace()/destroy()` program filters; `cxgb4_tc_flower_replace()/destroy()/stats()` expose the tc entry points; `ch_flower_stats_handler()` polls counters via timer/workqueue.
- Dependencies: Linux flow dissector/action APIs, `rhashtable`, timer/workqueue infrastructure, cxgb4 filter programming (`cxgb4_get_free_ftid`, `__cxgb4_set_filter`, `cxgb4_del_filter`, `cxgb4_get_filter_counters`), chip-version gating via `CHELSIO_CHIP_VERSION`.
- Integration role: this is the main flower offload implementation and is shared with matchall for action translation; it also tracks max priority among hash filters through `tc_hash_tids_max_prio`.
- Risks: pedit handling relies on offset/mask encoding conventions and only supports narrow field subsets; rewrite actions are only valid with redirect, which is enforced in software; hash-priority recomputation walks the whole table and is subtle under concurrent churn; stats polling updates `last_used` from jiffies, so user-visible time is approximate.
- Study notes: the most important conceptual layer is `struct ch_filter_specification`; most helper code exists to populate that struct safely from tc semantics.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_flower.h`
- Purpose: type definitions and prototypes for flower offload state, pedit field metadata, and NAT-mode translation.
- Important symbols/config: `struct ch_tc_flower_entry` stores the programmed filter spec, stats, rhashtable node, RCU head, and hardware filter id; pedit offset macros such as `PEDIT_IP4_SRC`, `PEDIT_TCP_SPORT_DPORT`; `enum cxgb4_action_natmode_flags`; `struct cxgb4_natmode_config`.
- Dependencies: `net/pkt_cls.h`, `struct ch_filter_specification`, `enum chip_type`.
- Integration role: shared ABI between flower implementation and other tc offload code, especially matchall and any caller needing action validation helpers.
- Risks: the pedit offset constants must match Linux tc mangle header offset conventions exactly; `tc_flower_cookie` is the hash key, so cookie uniqueness is assumed externally.
- Study notes: read this header before the `.c` file to decode the pedit/NAT-mode translation tables.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_matchall.c`
- Purpose: offloads two tc matchall cases: ingress matchall using hardware filters plus optional mirroring, and egress matchall using scheduler/policer traffic classes.
- Important symbols: `cxgb4_policer_validate()` constrains police actions; `cxgb4_matchall_egress_validate()` checks only one police action, link-rate bounds, and queue/class conflicts; `cxgb4_matchall_alloc_tc()/free_tc()` allocate scheduler classes and bind all queues; ingress path uses `cxgb4_matchall_mirror_alloc()`, `cxgb4_matchall_add_filter()`, and dual filter creation for IPv4/IPv6 (`CXGB4_FILTER_TYPE_MAX`); public entry points are `cxgb4_tc_matchall_replace()/destroy()/stats()`.
- Dependencies: scheduler API from `sched.h`, filter API, tc flower action parser (`cxgb4_process_flow_actions` / `cxgb4_validate_flow_actions`), mirror helpers, link speed query `t4_get_link_params()`.
- Integration role: reuses flower action translation for ingress matchall while separately using the Chelsio scheduler subsystem for egress policing.
- Risks: ingress allocates one filter per address family and keeps state in per-port arrays, so partial failure cleanup must remain correct; egress assumes all queues on the port can be rebound to one class; stats aggregate counters from multiple ingress filters and only support the ingress offload case in `stats()`.
- Study notes: matchall is not a generalized classifier here; it is two special-purpose offload paths with strict action constraints.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_matchall.h`
- Purpose: per-port state definitions and prototypes for tc matchall offload.
- Important symbols: `enum cxgb4_matchall_state`; `struct cxgb4_matchall_egress_entry` tracks hardware traffic class and cookie; `struct cxgb4_matchall_ingress_entry` tracks per-family filter tids/specs, mirror VI, and aggregate stats; `struct cxgb4_tc_matchall` owns the per-port table.
- Dependencies: `net/pkt_cls.h`, `CXGB4_FILTER_TYPE_MAX`, `struct ch_filter_specification`.
- Integration role: shared storage used by matchall setup/teardown and adapter cleanup paths.
- Risks: ingress state aggregates multiple filters behind one cookie, so destroy/stats assume those arrays remain coherent.
- Study notes: this header makes the split between ingress filter-based offload and egress traffic-class offload explicit.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_mqprio.c`
- Purpose: implements `mqprio` hardware offload by creating per-TC scheduler classes, allocating ETHOFLD software/hardware queues, binding flowc contexts to classes, and reconfiguring netdev queue mapping.
- Important symbols: `cxgb4_mqprio_validate()` enforces full hardware offload, channel mode, BW-rate shaping, non-overlapping queue ranges, and link-rate limits; `cxgb4_mqprio_alloc_hw_resources()/free_hw_resources()` manage adapter-wide ETHOFLD RX/TXQ infrastructure with refcounting; `cxgb4_mqprio_alloc_tc()/free_tc()` manage per-port scheduler classes; `cxgb4_mqprio_enable_offload()/disable_offload()` allocate EOTIDs, `sge_eosw_txq`, class bindings, and netdev TC queue layout; top-level API is `cxgb4_setup_tc_mqprio()`.
- Dependencies: scheduler subsystem, `tid_info` EOTID bitmap helpers from `cxgb4_uld.h`, SGE queue alloc/free functions, IRQ/MSI-X helpers, netdev TC helpers (`netdev_set_num_tc`, `netdev_set_tc_queue`, `netif_set_real_num_tx_queues`).
- Integration role: ties Linux mqprio shaping into Chelsio ETHOFLD transport by redirecting selected traffic classes onto special Tx queues with flow-control completions.
- Risks: offload reconfiguration forces interface traffic quiesce by stopping carrier/queues rather than doing a fully live migration; cleanup paths are deep and stateful; EOTID/class binding waits on completions and can timeout; queue count zero has special meaning (fallback to normal NIC queues) and is easy to misread.
- Study notes: there are two layers of queues here: adapter-wide ETHOFLD hardware queues and per-port software Tx queues keyed by EOTID.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_mqprio.h`
- Purpose: constants, state structs, and prototypes for mqprio offload.
- Important symbols/config: descriptor defaults for ETHOFLD SW/HW TX/RX/FL queues, `CXGB4_FLOWC_WAIT_TIMEOUT`; `enum cxgb4_mqprio_state`; `struct cxgb4_tc_port_mqprio` stores active mqprio config, per-netdev `eosw_txq` array, and TC-to-hardware-class map; `struct cxgb4_tc_mqprio` carries adapter-wide refcount and mutex.
- Dependencies: `net/pkt_sched.h`, `struct sge_eosw_txq`.
- Integration role: shared state between mqprio setup paths and adapter shutdown/cleanup.
- Risks: array sizes are driven by `TC_QOPT_MAX_QUEUE` and `adap->tids.neotids`; mismatches with runtime hardware limits would be serious.
- Study notes: this header is the quickest way to see that mqprio uses both per-port and adapter-wide state.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32.c`
- Purpose: offloads classic `tc u32` classifier rules into Chelsio hardware filters, including linked buckets for transport-header jumps.
- Important symbols: `fill_match_fields()` maps `tc_u32_key` offsets to filter fields using descriptor tables from `cxgb4_tc_u32_parse.h`; `fill_action_fields()` only supports one action, either drop or egress redirect to another adapter port; `cxgb4_config_knode()` validates protocol, chooses an FTID, handles root vs linked buckets, records jump metadata, builds `struct ch_filter_specification`, and programs the filter; `cxgb4_delete_knode()` scans filter tables by `tc_cookie`, deletes the target filter, and recursively removes filters associated with a deleted link handle.
- Dependencies: tc u32 kernel API/macros (`TC_U32_USERHTID`, `TC_U32_NODE`), filter programming API, bitmap helpers, parse tables in `cxgb4_tc_u32_parse.h`.
- Integration role: older tc offload path alongside flower/matchall; maintains its own jump table `adapter->tc_u32` to emulate u32 linked-bucket parsing in hardware.
- Risks: delete path linearly scans both high-priority and normal filter tables and depends on `fs.tc_cookie` uniqueness; only a narrow subset of matches/actions is supported; linked-bucket state is partially separate from hardware state, so software/hardware divergence would be painful.
- Study notes: the central idea is “compile u32 parsing structure into a one-shot hardware filter spec,” with limited support for jumps to TCP/UDP headers.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32.h`
- Purpose: minimal public wrapper for tc u32 offload.
- Important symbols: `can_tc_u32_offload()` gates offload on `NETIF_F_HW_TC` and initialized `adap->tc_u32`; prototypes for config/delete/init/cleanup.
- Dependencies: `net/pkt_cls.h`, `netdev2adap()`, `struct cxgb4_tc_u32_table`.
- Integration role: exported interface for the main driver tc setup path.
- Risks: capability check is simple and does not encode finer hardware restrictions.
- Study notes: this header is intentionally thin; the real behavior lives in the parser header and `.c`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32_parse.h`
- Purpose: declarative translation tables and helpers that map u32 offsets/masks into `struct ch_filter_specification` fields, including support for next-header “jumps.”
- Important symbols: `struct cxgb4_match_field`; IPv4/IPv6 fill helpers for TOS, frag, proto, src/dst addresses; `cxgb4_fill_l4_ports()`; static descriptor arrays `cxgb4_ipv4_fields`, `cxgb4_ipv6_fields`, `cxgb4_tcp_fields`, `cxgb4_udp_fields`; `struct cxgb4_next_header` plus `cxgb4_ipv4_jumps[]` and `cxgb4_ipv6_jumps[]`; `struct cxgb4_link` and flexible array `struct cxgb4_tc_u32_table`.
- Dependencies: tc u32 selector/key structs, endianness helpers, `struct ch_filter_specification`.
- Integration role: pure translation layer used by `cxgb4_tc_u32.c` to recognize legal u32 programs and cache link/jump state.
- Risks: offsets are hardcoded to exact wire header layouts; IPv4 frag handling only accepts specific encodings; IPv6 support assumes jumps directly past the fixed 40-byte header and does not model extension headers.
- Study notes: this file effectively documents the supported u32 subset better than the code in `cxgb4_tc_u32.c`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_thermal.c`
- Purpose: exposes adapter temperature through the Linux thermal framework.
- Important symbols: `cxgb4_thermal_get_temp()` queries firmware param `FW_PARAM_DEV_DIAG_TMP`; `trip` is a single global `THERMAL_TRIP_CRITICAL`; `cxgb4_thermal_init()` queries `FW_PARAM_DEV_DIAG_MAXTMPTHRESH`, registers a thermal zone, and enables it; `cxgb4_thermal_remove()` unregisters.
- Dependencies: thermal core APIs, firmware parameter query `t4_query_params()`, adapter `ch_thermal` state from `cxgb4.h`.
- Integration role: lightweight monitoring hook driven entirely by firmware-reported diagnostics.
- Risks: returns `-1` instead of a normal errno on read failure; `trip` is a file-scope static object mutated at init time, so multi-adapter behavior depends on how thermal core copies trip data; only one critical trip is modeled.
- Study notes: this code is firmware-parameter glue, not a complex sensor driver.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_uld.c`
- Purpose: core registration/attachment framework for Chelsio upper-layer drivers (RDMA, iSCSI, crypto, TLS, etc.), including SGE queue allocation, IRQ setup, lifecycle, and exported registration APIs.
- Important symbols: `uldrx_handler()` dispatches received CPLs to ULD callbacks and handles `CPL_FW4_MSG` encapsulation; `cfg_queues_uld()` computes RX/CIQ topology; `alloc_uld_rxqs()` / `setup_sge_queues_uld()` and `setup_sge_txq_uld()` allocate SGE resources; `uld_init()` fills `struct cxgb4_lld_info`; `uld_attach()` calls the ULD’s `add()` callback; `cxgb4_uld_alloc_resources()` is the end-to-end attach pipeline; exported APIs are `cxgb4_register_uld()` and `cxgb4_unregister_uld()`.
- Dependencies: global `adapter_list`, `uld_list`, `uld_mutex` (declared elsewhere), SGE alloc/free routines, MSI-X management, firmware params, offload capability helpers (`is_offload`, `is_pci_uld`), notifier registration, and ULD callback ABI from `cxgb4_uld.h`.
- Integration role: this is the adapter-side plugin system for all Chelsio offload stacks; it owns per-ULD queue provisioning and publishes low-level hardware/resource info through `cxgb4_lld_info`.
- Risks: many staged allocation paths with unwind logic; queue counts are topology-sensitive and depend on online CPUs/ports; kTLS enable/disable places adapter-wide restrictions and checks ongoing ULD usage via TID counters; txq sharing for `CXGB4_TX_OFLD` uses reference counting and must stay balanced.
- Study notes: if researching any Chelsio offload protocol, this file is the first place to understand how that ULD gets resources and callbacks.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_uld.h`
- Purpose: major public ABI for Chelsio ULDs, including TID/EOTID management, filter async contexts, low-level resource descriptors, and registration callbacks.
- Important symbols/config: TID helpers and `struct tid_info`; inline EOTID allocation/free helpers; `struct filter_ctx`; kTLS refcount wrapper `struct chcr_ktls`; `enum cxgb4_uld`, `enum cxgb4_tx_uld`, `enum cxgb4_state`, `enum cxgb4_control`; `struct cxgb4_lld_info` passed to ULDs; `struct cxgb4_uld_info` callback table; many exported helper prototypes for filters, tx, mtu selection, TPTE reads, BAR2 queue register lookup.
- Dependencies: heavy coupling to adapter internals, SGE queueing, TLS/IPsec conditional APIs, filter subsystem, l2t, PCI/netdevice types.
- Integration role: the contract between the base NIC driver and all attached offload subsystems; also provides helper APIs used by sibling cxgb4 modules.
- Risks: this ABI is wide and stateful; many fields in `cxgb4_lld_info` expose hardware semantics directly, so version drift between core and ULD would be dangerous.
- Study notes: distinguish between connection TIDs, filter TIDs, server TIDs, and ETHOFLD TIDs; they are all managed from the same `tid_info` but serve different subsystems.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/l2t.c`
- Purpose: manages the software shadow of the hardware Layer-2 Table (L2T), neighbor resolution state, pending packet queues, and switching-only MAC entries.
- Important symbols: `struct l2t_data` flexible table; hash functions `arp_hash()` / `ipv6_hash()` keep IPv4 and IPv6 in separate bucket halves; `write_l2e()` sends `CPL_L2T_WRITE_REQ`; `cxgb4_l2t_send()` sends immediately, queues during resolution, or triggers neighbor revalidation; `cxgb4_l2t_get()` finds or allocates an entry keyed by nexthop, ifindex, vlan, and logical port; `t4_l2t_update()` reacts to neighbor changes; `t4_l2t_alloc_switching()` allocates un-hashed entries for switching filters; `t4_init_l2t()` allocates the table; debugfs support is in `t4_l2t_fops`.
- Dependencies: neighbour subsystem, skb queues, offload transmit `t4_ofld_send`, CPL message definitions, debugfs/seq_file, port/vlan metadata from `netdev2pinfo()` and VLAN helpers.
- Integration role: shared offload infrastructure for any path needing resolved destination MAC programming, including generic offload traffic and switching filters.
- Risks: correctness depends on careful interplay of table lock, per-entry spinlock, and refcounts; unresolved packets can queue on `arpq`; switching entries are intentionally invisible to normal neighbor updates; synchronous vs asynchronous `L2T_WRITE_REQ` handling affects when queued packets are released.
- Study notes: the entry is simultaneously a hardware shadow record, a hash-chain node, and a hash bucket head; that dual use explains some unusual field layout and allocation logic.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/l2t.h`
- Purpose: declarations for L2T states, entry structure, skb callback metadata, and public L2T APIs.
- Important symbols: `VLAN_NONE`, `L2T_SIZE`, `enum` of L2T states including `L2T_STATE_SWITCHING`; `struct l2t_entry`; `struct l2t_skb_cb` and `t4_set_arp_err_handler()`; APIs like `cxgb4_l2t_get()`, `cxgb4_l2t_send()`, `t4_l2t_update()`, `t4_l2t_alloc_switching()`, `cxgb4_check_l2t_valid()`.
- Dependencies: Linux ethernet/spinlock/atomic types, `struct cpl_l2t_write_rpl`.
- Integration role: shared interface for other cxgb4 modules and external users of the L2T/offload transmit path.
- Risks: callers interact directly with refcounted mutable entries, so lifetime discipline (`cxgb4_l2t_release`) matters.
- Study notes: the state machine names here are essential for reading `l2t.c`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/sched.c`
- Purpose: software manager for Chelsio hardware scheduling classes, including class allocation/free, binding queues or ETHOFLD flowc contexts to classes, and firmware programming.
- Important symbols: `t4_sched_class_fw_cmd()` wraps `t4_sched_params()` add/del; `t4_sched_bind_unbind_op()` uses either firmware params (`EQ_SCHEDCLASS_ETH`) for normal queues or `cxgb4_ethofld_send_flowc()` for ETHOFLD flow-control bindings; `cxgb4_sched_class_bind()/unbind()` are public bind APIs; `cxgb4_sched_class_alloc()/free()` manage class lifetime and reuse; `t4_init_sched()` / `t4_cleanup_sched()` manage per-port scheduler tables.
- Dependencies: `sched.h` structs, port `sched_tbl`, queue context IDs from `sge_eth_txq`, scheduler firmware API `t4_sched_params`, link speed query `t4_get_link_params`.
- Integration role: common substrate used by tc matchall egress policing and mqprio offload.
- Risks: class reuse is only allowed for flow-mode classes and depends on exact param matching; free path resets class max rate back to link speed; bind/unbind walks linked lists of entries and depends on refcount balance for auto-free.
- Study notes: there are two distinct binding domains: ordinary NIC tx queue contexts and ETHOFLD flowc TIDs.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/sched.h`
- Purpose: scheduling subsystem types, constants, inline capability checks, and public prototypes.
- Important symbols/config: `SCHED_CLS_NONE`, `FW_SCHED_CLS_NONE`, `SCHED_MAX_RATE_KBPS`; bind types `SCHED_QUEUE` and `SCHED_FLOWC`; `struct ch_sched_class` with stored params, bind type, entry list, and refcount; `struct sched_table` flexible array; `can_sched()` and `valid_class_id()`.
- Dependencies: Linux spinlock/atomic types, `struct ch_sched_queue`, `struct ch_sched_flowc`, `struct ch_sched_params` from broader driver headers.
- Integration role: interface consumed by tc matchall, mqprio, and other cxgb4 code needing traffic-class manipulation.
- Risks: class IDs are local to each port’s `sched_tbl`; callers must validate against per-port table size, not a global adapter limit.
- Study notes: this header is the compact map of the scheduling model before reading the implementation.
