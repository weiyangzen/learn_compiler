## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mp.c`
- Purpose: implements IPv4 FIB-driven LAG multipath offload state for `mlx5_lag`; it watches route/nexthop notifier events, tracks one selected multipath route in `ldev->lag_mp.fib`, and switches LAG mode/port affinity accordingly.
- Key symbols: `mlx5_lag_multipath_check_prereq()` gates support to ready 2-port devices with eswitch multipath prereqs; `mlx5_lag_set_port_affinity()` synthesizes a `lag_tracker`, emits `MLX5_DEV_EVENT_PORT_AFFINITY`, then calls `mlx5_modify_lag()`; `mlx5_lag_fib_route_event()` chooses between single-port affinity, normal affinity, or first-time `MLX5_LAG_MODE_MULTIPATH` activation; `mlx5_lag_fib_nexthop_event()` reacts to `FIB_EVENT_NH_ADD/DEL`; `mlx5_lag_fib_event()` copies notifier payloads into `mlx5_fib_event_work` and holds `fib_info` refs for deferred processing.
- Dependencies/integration/risks: depends on Linux FIB notifier API, RTNL locking, LAG core helpers, eswitch multipath capability checks, and the driver event chain. Workqueue deferral avoids doing heavy state changes in notifier context, but correctness depends on `mfi` staleness handling and on route-selection heuristics that only track one destination/prefix and reject duplicate nexthops on the same device.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mp.h`
- Purpose: public interface for multipath LAG support and its per-LAG state container.
- Key symbols: `enum mlx5_lag_port_affinity` encodes normal / port1 / port2 pinning; `struct lag_mp` holds the FIB notifier, tracked route tuple (`mfi`, `priority`, `dst`, `dst_len`), and a workqueue.
- Dependencies/integration/risks: feature is compiled only with `CONFIG_MLX5_ESWITCH`; otherwise all helpers become no-ops or `false`, so callers must tolerate silent feature absence.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mpesw.c`
- Purpose: implements LAG `MPESW` mode, where multiple ports participate through eswitch metadata and shared FDB handling rather than route affinity.
- Key symbols: `mlx5_mpesw_metadata_set()/cleanup()` allocate per-PF match metadata, program uplink ingress metadata, notify `MLX5_DEV_EVENT_MULTIPORT_ESW`, and free on rollback; `mlx5_lag_enable_mpesw()` validates mode/capability prereqs, removes devices, activates LAG in `MLX5_LAG_MODE_MPESW`, rescans drivers, reloads IB reps, and updates aggregate vport speed; `mlx5_lag_mpesw_queue_work()` wraps mode changes in workqueue/completion-based serialization; `mlx5_lag_mpesw_do_mirred()` rejects forwarding to a bond in MPESW mode.
- Dependencies/integration/risks: relies on eswitch offloads, `port_select_flow_table`, shared FDB support, devcom lock ordering, and driver rescan/reload flows. Failure handling is elaborate but fragile: device removal, LAG activation, IB rep reload, metadata programming, and driver rescans all have rollback edges.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mpesw.h`
- Purpose: declarations and state for MPESW mode.
- Key symbols: `struct lag_mpesw` stores per-port metadata IDs; `enum mpesw_op` distinguishes async enable/disable; `struct mlx5_mpesw_work_st` is the queued operation with completion/result.
- Dependencies/integration/risks: ESWITCH-gated APIs expose `mlx5_lag_mpesw_enable/disable`, mode check, mirred filtering, and port-change speed-update handlers; non-eswitch builds stub out only a subset, so callers still use visible APIs but get inert behavior.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/port_sel.c`
- Purpose: builds and updates hardware port-selection flow steering for LAG hashing, using match definers plus TTC tables to map traffic classes/buckets to uplinks.
- Key symbols: `mlx5_lag_set_definer[_inner]()` chooses match-definer format IDs and mask fields by traffic type, tunnel status, and hash policy; `mlx5_lag_create_port_sel_table()` creates a `MLX5_FLOW_NAMESPACE_PORT_SEL` table and one hash-split flow group whose rules point each bucket to an uplink VHCA ID; `set_tt_map()` derives which `MLX5_TT_*` classes and tunnel handling are needed from `enum netdev_lag_hash`; `mlx5_lag_port_sel_create()` constructs definers then inner/outer TTCs; `mlx5_lag_port_sel_modify()` patches rule destinations when bucket-to-port mapping changes.
- Dependencies/integration/risks: tightly coupled to `lib/fs_ttc`, flow-definer formats (`22/23/29/30/31/32/0`), LAG bucket arrays, and device capabilities like `vhca_id`. Cleanup/rollback paths are explicit but complex; correctness depends on `ports[]` being 1-indexed device indices and on consistent `ldev->v2p_map` state during modification.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/port_sel.h`
- Purpose: data structures and API for LAG port-selection steering objects.
- Key symbols: `struct mlx5_lag_definer` bundles one match definer, flow table/group, and `rules[MLX5_MAX_PORTS * MLX5_LAG_MAX_HASH_BUCKETS]`; `struct mlx5_lag_ttc` holds a TTC plus per-traffic-type definers; `struct mlx5_lag_port_sel` tracks enabled traffic types and outer/inner TTC stacks.
- Dependencies/integration/risks: APIs are only active under `CONFIG_MLX5_ESWITCH`; callers depend on persistent sizing assumptions around `MLX5_MAX_PORTS` and `MLX5_LAG_MAX_HASH_BUCKETS`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/aso.c`
- Purpose: low-level creation and operation of an ASO send queue plus completion queue for firmware “access ASO” transactions.
- Key symbols: private `struct mlx5_aso` tracks CQ/SQ work queues, doorbell mapping, SQN, producer/consumer counters; `mlx5_aso_create_cq()/mlx5_aso_create_sq()` allocate WQs, compose firmware `create_cq`/`create_sq` inputs, and move the SQ to `RDY`; `mlx5_aso_build_wqe()` fills control segment opcode/QPN/object ID; `mlx5_aso_get_wqe()` returns a zeroed cyclic WQE slot; `mlx5_aso_post_wqe()` advances `pc`, updates DB record, and rings UAR with ordering barriers; `mlx5_aso_poll_cq()` consumes one CQE and validates opcode.
- Dependencies/integration/risks: depends on mlx5 queue abstractions, register layouts, timestamp-mode choice from `clock.h`, and direct MMIO doorbells. The code assumes tiny fixed queue sizes (`log_cq_size = 1`, `log_wq_sz = 1`), manual barrier discipline, and synchronous CQ polling; misuse can easily cause CQ overruns or missed completions.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/aso.h`
- Purpose: public ASO constants, wire-format segments, and helper prototypes.
- Key symbols: WQE sizing macros (`MLX5_ASO_WQEBBS`, `_DATA`), `struct mlx5_wqe_aso_ctrl_seg`, `struct mlx5_wqe_aso_data_seg`, `struct mlx5_aso_wqe[_data]`, condition/data-mask enums, and opcode-mod values for IPsec/flow meter/MACsec.
- Dependencies/integration/risks: this header is ABI-adjacent because it defines exact WQE layout consumed by hardware; note `ASO_CTRL_READ_EN` is defined twice, which is harmless but noisy.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/clock.c`
- Purpose: full PTP/HW clock implementation for mlx5, including internal/free-running timer conversion, real-time clock programming, PPS in/out, cross-timestamping, overflow maintenance, and shared-clock coordination across functions.
- Key symbols: `mlx5_clock_priv` wraps `struct mlx5_clock` with optional shared-clock mutex and owning `mdev`; `mlx5_read_time()` reads either internal or real-time registers with wrap handling and optional system timestamps; PTP ops are implemented by `mlx5_ptp_gettimex`, `mlx5_ptp_settime`, `mlx5_ptp_adjtime`, `mlx5_ptp_adjfine`, `mlx5_ptp_adjphase`, `mlx5_ptp_enable`, `mlx5_ptp_verify`, and cross-stamp helpers around `MTCTR`; PPS handling spans `mlx5_extts_configure()`, `mlx5_perout_configure()`, `mlx5_pps_event()`, and `mlx5_pps_out()`; init/teardown goes through `mlx5_init_clock()`, shared-clock registration via devcom, and load/unload EQ notifier arming.
- Dependencies/integration/risks: depends on many firmware registers (`MRTCQ`, `MTUTC`, `MTCTR`, `MTPPS`, `MTPTM`), `ptp_clock_kernel`, EQ notifications, and devcom shared-clock matching by RT clock identity. Major risks are lock/order complexity (`mutex` + `seqlock` + devcom sem), shared ownership migration across peer functions, capability-dependent behavior divergence between real-time and free-running modes, and many error paths where PTP device exists but some subfeatures do not.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/clock.h`
- Purpose: public clock/PPS data structures plus inline timestamp conversion helpers and feature-gated entry points.
- Key symbols: `struct mlx5_pps`, `struct mlx5_timer`, `struct mlx5_clock`; `mlx5_is_real_time_rq()/sq()` read timestamp format caps; `mlx5_timecounter_cyc2time()` converts device cycles under seqlock; `REAL_TIME_TO_NS` and `mlx5_real_time_cyc2time()` decode split seconds/nanoseconds format.
- Dependencies/integration/risks: all substantive APIs are gated by `CONFIG_PTP_1588_CLOCK`; callers in non-PTP builds get inert stubs, so code using `mdev->clock` must tolerate a dummy/null behavior model.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/crypto.c`
- Purpose: manages encryption key objects (DEKs) for crypto offloads, including direct single-object creation and pooled bulk allocation/reuse with deferred `SYNC_CRYPTO`.
- Key symbols: `mlx5_crypto_dek_fill_key()` validates 128/256-bit keys and writes the firmware object layout; `mlx5_crypto_create_dek_bulk()` / `mlx5_crypto_modify_dek_key()` back pooled allocation; `struct mlx5_crypto_dek_pool` tracks bulk lists (`avail`, `partial`, `full`, `sync`, `wait_for_free`, `destroy`) and two work items; `mlx5_crypto_dek_pool_pop()/push()` allocate and free per-key handles while updating `need_sync` and `in_use` bitmaps; `mlx5_crypto_dek_sync_work_fn()` issues `SYNC_CRYPTO` then reclassifies bulks, keeping at most one idle bulk; `mlx5_crypto_dek_init()` enables bulk mode if `log_dek_max_alloc` exists.
- Dependencies/integration/risks: depends on general-object firmware commands, `mlx5e_res.hw_objs.pdn`, crypto capability bits, and background workqueues for sync/destroy. The pool logic is stateful and subtle: `need_sync`/`in_use` encode a four-state lifecycle, sync thresholds are heuristic, and correctness relies on serialized mutation under `pool->lock`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/crypto.h`
- Purpose: public crypto key/dek pool API.
- Key symbols: acceleration-purpose enum aliases (`TLS`, `IPSEC`, `MACSEC`, `PSP`), raw `mlx5_create_encryption_key()` / `mlx5_destroy_encryption_key()`, pooled `mlx5_crypto_dek_pool_*`, per-DEK create/destroy, ID accessor, and global pool capability init/cleanup.
- Dependencies/integration/risks: purpose IDs map directly to firmware object purposes, so callers must use matching offload type; header exposes opaque structs to keep pool internals private.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/devcom.c`
- Purpose: generic inter-device component registry for mlx5 peer coordination, with match attributes, shared readiness state, peer iteration, and broadcast events with rollback.
- Key symbols: global lists `devcom_dev_list` and `devcom_comp_list`; `mlx5_devcom_register_device()` wraps a `mlx5_core_dev` in refcounted `mlx5_devcom_dev`; `mlx5_devcom_register_component()` finds or creates a refcounted `mlx5_devcom_comp` keyed by component ID + match attr + optional namespace; `mlx5_devcom_send_event()` calls the registered handler on peers and rolls back prior peers on failure; peer iteration uses `mlx5_devcom_for_each_peer_begin/end()` plus `mlx5_devcom_get_next_peer_data[_rcu]()`.
- Dependencies/integration/risks: used by shared clock, MPV/IPsec, and other multi-function coordination. Concurrency is nontrivial: global mutexes protect registries, each component has an RW semaphore and RCU data pointer, and `ready` must be set under the component lock for iteration to proceed safely.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/devcom.h`
- Purpose: public devcom types and APIs.
- Key symbols: `union mlx5_devcom_match_key`, `struct mlx5_devcom_match_attr`, component enum (`ESW_OFFLOADS`, `MPV`, `HCA_PORTS`, `SD_GROUP`, `SHARED_CLOCK`), event-handler typedef, registration/event/peer-iteration helpers, and convenience `for_each_peer_entry` macros.
- Dependencies/integration/risks: component matching includes optional network namespace via `MLX5_DEVCOM_MATCH_FLAGS_NS`; consumers must obey the begin/end locking protocol around peer iteration.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/dm.c`
- Purpose: software-managed device-memory allocator for SW ICM object regions used by steering/header-modify/encap resources.
- Key symbols: `struct mlx5_dm` stores per-region allocation bitmaps under one spinlock; `mlx5_dm_create()` checks general-object SW_ICM support and allocates bitmaps sized from capability-reported log sizes; `mlx5_dm_sw_icm_alloc()` validates length/alignment, reserves a zero area in the proper bitmap, then creates a `SW_ICM` general object and returns physical address + object ID; `mlx5_dm_sw_icm_dealloc()` destroys the object then clears the bitmap range.
- Dependencies/integration/risks: depends on `MLX5_CAP_DEV_MEM` address/size capability fields and `CREATE/DESTROY_GENERAL_OBJECT`. Size constraints are strict: `length` must be a power of two and block-aligned; failure after bitmap reservation must correctly unwind.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/eq.h`
- Purpose: declarations and small helpers for EQ/CQ infrastructure.
- Key symbols: `struct mlx5_eq`, `mlx5_eq_async`, `mlx5_eq_comp`, `mlx5_eq_tasklet`, `mlx5_cq_table`; inline helpers `eq_get_size()`, `get_eqe()`, `next_eqe_sw()`, and `eq_update_ci()` encode owner-bit handling and doorbell update format.
- Dependencies/integration/risks: ABI-adjacent to hardware EQE layout and doorbell semantics; consumers must respect owner-bit logic and write ordering when acknowledging/arming EQs.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/events.h`
- Purpose: small event API for port-module status/error accounting and generic event notification.
- Key symbols: status/error enums, masks, `struct mlx5_pme_stats`, `mlx5_get_pme_stats()`, and `mlx5_notifier_call_chain()`.
- Dependencies/integration/risks: consumers like LAG MP/MPESW use `mlx5_notifier_call_chain()` to signal device-local event listeners; this header only exposes the contract, not registration/dispatch internals.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_chains.c`
- Purpose: creates and manages chained/prioritized flow-table graphs for tc/eswitch-style steering, including restore metadata on misses and automatic linkage across chain/prio/level tables.
- Key symbols: `struct mlx5_fs_chains` owns two rhashtables (`chains_ht`, `prios_ht`), default/end FTs, namespace parameters, and optional chain-ID mapping context; `mlx5_chains_create_table()` decides managed vs unmanaged table creation based on `IGNORE_FLOW_LEVEL` support; `create_chain_restore()` allocates chain mappings and miss `modify_hdr`/restore rules; `mlx5_chains_create_prio()` creates one table, reserved miss group, and miss rule to `next_ft`, then updates previous priority levels through `mlx5_chains_update_prio_prevs()`; public APIs are `mlx5_chains_get_table()/put_table()`, chain-range/prio-range helpers, global-table creation, and chain mapping add/remove.
- Dependencies/integration/risks: depends on fs core namespaces, mapping IDs, eswitch restore rules, modify-header support, and rhashtable lifetime rules. The miss-chain topology is subtle, especially with unmanaged tables and `FLOW_ACT_IGNORE_FLOW_LEVEL`; refcount mistakes would leak or prematurely tear down shared chain/prio objects.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_chains.h`
- Purpose: public interface for chained flow-table management.
- Key symbols: `enum mlx5_chains_flags`, `struct mlx5_chains_attr`, and APIs for capability queries, table get/put, end/global table access, chain mapping, create/destroy, and end-FT replacement.
- Dependencies/integration/risks: feature exists only with `CONFIG_MLX5_CLS_ACT`; otherwise most entry points are stubbed to `ERR_PTR(-EOPNOTSUPP)` or no-ops, so callers must branch on availability.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_ttc.c`
- Purpose: builds TTC (traffic-type classifier) flow tables that steer packets by L3/L4/tunnel/IPsec traffic type to per-type destinations.
- Key symbols: `struct mlx5_ttc_table` contains flow groups, per-traffic-type rules, optional tunnel rules, and an IPsec-rule refcount mutex; `mlx5_ttc_get_fs_groups()` selects flow-group layouts based on L4-type match support and `ipsec_rss`; `mlx5_create_ttc_table_groups()` / `mlx5_create_inner_ttc_table_groups()` lay out groups for TCP/UDP, generic L4, L3, any, and optional ESP/decrypted-ESP buckets; `mlx5_generate_ttc_table_rules()` and inner variant create default rules; `mlx5_ttc_create_ipsec_rules()` overlays decrypted-ESP outer/inner classifiers that forward to normal TIR destinations.
- Dependencies/integration/risks: depends on namespace-specific field-support caps, tunnel protocol caps, flow-table APIs, and IPsec-specific match fields. The rule/group layout is capability-sensitive; ESP handling is special-cased and reference-counted, so consumers must pair create/destroy correctly.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_ttc.h`
- Purpose: public TTC enums, parameter block, and APIs.
- Key symbols: `enum mlx5_traffic_types`, `enum mlx5_tunnel_types`, `struct mlx5_ttc_rule`, `struct ttc_params`, TTC create/destroy and forwarding APIs, tunnel helpers, and decrypted-ESP type predicate.
- Dependencies/integration/risks: this header defines the traffic-type numbering consumed across TTC, port-selection, and IPsec code, so enum stability matters for array indexing and bitmap sizing.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/geneve.c`
- Purpose: manages a single firmware GENEVE TLV option object shared by users on one device.
- Key symbols: `struct mlx5_geneve` stores the currently programmed `opt_class`, `opt_type`, object ID, mutex, and refcount; `mlx5_geneve_tlv_option_add()` either reuses the existing object if class/type match or creates a new `GENEVE_TLV_OPT` general object; `mlx5_geneve_tlv_option_del()` decrements the refcount and destroys the firmware object when the last user leaves.
- Dependencies/integration/risks: only enabled for `CONFIG_MLX5_ESWITCH`; supports exactly one active class/type tuple, so concurrent users needing different TLVs get `-EOPNOTSUPP`. Length participates only at create time, so study the reuse semantics if callers might vary it.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/geneve.h`
- Purpose: opaque GENEVE TLV-object API.
- Key symbols: create/destroy plus add/delete TLV option functions taking `struct geneve_opt`.
- Dependencies/integration/risks: eswitch-only; stubs in non-eswitch builds hide the feature by returning `NULL`/success, so callers should not treat `NULL` as a hard failure unless eswitch support is required.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/gid.c`
- Purpose: reserves and allocates a subset of RoCE GID table entries for internal driver use, and programs individual RoCE address slots.
- Key symbols: `mlx5_init_reserved_gids()` seeds `ida` state from `roce_address_table_size`; `mlx5_core_reserve_gids()` shifts the reserve window downward while enforcing `MLX5_MAX_RESERVED_GIDS`; `mlx5_core_reserved_gid_alloc()/free()` allocate/free indices within the reserved range; `mlx5_core_roce_gid_set()` fills `set_roce_address_in` with MAC/GID/VLAN/version/L3-type and optional `vhca_port_num`.
- Dependencies/integration/risks: depends on RoCE and Ethernet port capabilities, `ida`, and the `SET_ROCE_ADDRESS` command. Reservation is global mutable state in `dev->roce.reserved_gids`, so mismatched reserve/unreserve or alloc/free would corrupt the reserved window.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv.c`
- Purpose: thin Hyper-V config-space wrapper for block reads/writes and invalidate callback registration.
- Key symbols: `mlx5_hv_config_common()` enforces `HV_CONFIG_BLOCK_SIZE_MAX` block alignment/size, maps byte offsets to block IDs, and calls `hyperv_read_cfg_blk()` / `hyperv_write_cfg_blk()`; `mlx5_hv_register_invalidate()` and `mlx5_hv_unregister_invalidate()` proxy Hyper-V block-invalidate registration.
- Dependencies/integration/risks: active only with `CONFIG_PCI_HYPERV_INTERFACE`; code assumes all accesses are exact one-block operations, so higher layers must chunk larger payloads.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv.h`
- Purpose: Hyper-V helper declarations behind a config gate.
- Key symbols: read/write config and invalidate register/unregister prototypes.
- Dependencies/integration/risks: there are no fallback stubs here, so users must build-guard includes/calls with `CONFIG_PCI_HYPERV_INTERFACE` transitively.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv_vhca.c`
- Purpose: Hyper-V VHCA coordination layer that multiplexes control/invalidate traffic to per-feature “agents” over config blocks.
- Key symbols: `struct mlx5_hv_vhca` owns a singlethread workqueue, agent array, and lock; `mlx5_hv_vhca_init()` registers block invalidation and creates the control agent; `mlx5_hv_vhca_invalidate()` queues invalidate work, which fans out to agents whose bit is set in the block mask; the control agent reads block 0, updates capabilities, dispatches `control` callbacks, and writes back command ack; `mlx5_hv_vhca_agent_create()/destroy()` manage agent slots and trigger control-block refresh; `mlx5_hv_vhca_agent_write()` chunks agent data into `mlx5_hv_vhca_data_block` records with sequence/offset metadata.
- Dependencies/integration/risks: depends on `hv.c` block I/O and one config-block namespace per agent type. The control protocol is simple but brittle: only one agent per type, block numbering is derived from type, and capability/command semantics are implicit in bitmasks.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv_vhca.h`
- Purpose: public VHCA-agent control API and control-block format.
- Key symbols: `enum mlx5_hv_vhca_agent_type`, `struct mlx5_hv_vhca_control_block`, lifecycle APIs for the VHCA container and agents, `mlx5_hv_vhca_agent_write()`, and opaque `priv` accessor.
- Dependencies/integration/risks: fully stubbed in non-Hyper-V builds; callers can compile against the API but must tolerate `NULL` objects and inert behavior.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/ipsec_fs_roce.c`
- Purpose: builds NIC/RDMA flow tables for RoCE-over-UDP traffic to interact with IPsec, including special MPV slave/master aliasing flows for multi-function setups.
- Key symbols: `struct mlx5_ipsec_rx_roce` and `mlx5_ipsec_tx_roce` hold FT/group/rule state plus alias IDs/keys; `ipsec_fs_roce_setup_udp_dport()` matches `ROCE_V2_UDP_DPORT`; RX creation (`mlx5_ipsec_fs_roce_rx_create()`) makes a NIC table with RoCE-hit and miss groups, then either a local RDMA FT or MPV alias path via `ipsec_fs_roce_rx_mpv_create()`, and installs RoCE-hit/miss rules through `ipsec_fs_roce_rx_rule_setup()`; TX creation mirrors this, either local or alias-based through `ipsec_fs_roce_tx_mpv_create()`; aliasing uses `mlx5_cmd_allow_other_vhca_access()` plus `mlx5_cmd_alias_obj_create()`.
- Dependencies/integration/risks: depends on RDMA and NIC IPsec namespaces, devcom peer discovery, MPV role checks, cross-VHCA flow-table alias capabilities, and random access keys. This is one of the most failure-prone pieces in the set: many objects span two devices, rollback crosses ownership boundaries, and event-driven recreate paths (`from_event`) must preserve alias keys.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/ipsec_fs_roce.h`
- Purpose: public RoCE/IPsec flow-steering API.
- Key symbols: RX/TX create/destroy, `mlx5_ipsec_fs_roce_ft_get()`, init/cleanup, and MPV-support probe.
- Dependencies/integration/risks: callers must pass a devcom pointer for MPV peer lookup and manage per-family RX lifetimes separately.
