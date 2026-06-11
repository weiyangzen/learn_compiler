## `sources/bpf-next/net/core/neighbour.c`
- Purpose: core neighbor-cache implementation for ARP/ND style L2 address resolution, including entry lifecycle, lookup/create/update/delete, garbage collection, proxy neighbors, and user-space control/reporting.
- Important symbols/config:
  - Locking model is documented up front: `tbl->lock` protects hash buckets; `neigh->lock` protects per-entry state, timer, queue; refcounts prevent destruction.
  - Allocation and hashing: `neigh_alloc()`, `neigh_hash_alloc()`, `neigh_hash_grow()`, `neigh_lookup()`, `___neigh_create()`.
  - Lifecycle/GC: `neigh_remove_one()`, `neigh_forced_gc()`, `neigh_periodic_work()`, `neigh_flush_*()`, `neigh_destroy()`.
  - State machine/timers: `neigh_timer_handler()`, `__neigh_event_send()`, `__neigh_update()`, `neigh_connect()`, `neigh_suspect()`, `neigh_invalidate()`, `neigh_probe()`.
  - Proxy neighbors: `pneigh_lookup/create/delete/ifdown`, `pneigh_enqueue()`, `neigh_proxy_process()`.
  - User interfaces: rtnetlink handlers `neigh_add/delete/get/dump_info`, table ops `neightbl_*`, procfs stats, sysctl registration.
- Dependencies:
  - Heavy use of RCU, spin/rw locks, timers, delayed work, skb queues, `net_device_ops` neighbor hooks, per-cpu stats, rtnetlink/netlink attribute parsing, procfs/sysctl, and `trace/events/neigh.h`.
  - Protocol/device callbacks are injected via `tbl->constructor`, `pconstructor`, `pdestructor`, `neigh_setup`, `ndo_neigh_construct/destroy`, `header_ops`, and `ops->solicit/error_report/output`.
- Integration role: central shared infrastructure under IPv4 ARP and IPv6 ND tables (`AF_INET`/`AF_INET6`), with exported helpers used by drivers and protocol stacks (`neigh_lookup`, `__neigh_create`, `neigh_update`, `neigh_xmit`, etc.).
- Risks:
  - Concurrency is the dominant hazard: many paths rely on precise ordering of RCU, table lock, entry lock, and refcount transitions.
  - State updates intentionally avoid “clever” callbacks while holding core locks; violating that elsewhere would deadlock easily.
  - Netlink/sysctl paths mutate live parameters and flags such as `NTF_EXT_LEARNED`, `NTF_MANAGED`, `NTF_EXT_VALIDATED`; semantics are subtle and tied to GC exemptions.
- Study notes:
  - Read in layers: table/hash management, per-entry NUD state machine, proxy-neighbor side path, then rtnetlink/sysctl/proc interfaces.
  - The file doubles as the ABI boundary for neighbor configuration/reporting, not just cache internals.

## `sources/bpf-next/net/core/net-procfs.c`
- Purpose: implements per-netns `/proc/net` views for device stats and packet-type registration state.
- Important symbols/config:
  - `/proc/net/dev`: `dev_seq_*()` and `dev_seq_printf_stats()` format `rtnl_link_stats64`.
  - `/proc/net/softnet_stat`: `softnet_seq_*()` expose per-CPU softnet counters and queue lengths.
  - `/proc/net/ptype`: `ptype_seq_*()` iterate device-local, per-netns, and hashed global `packet_type` lists.
  - `/proc/net/dev_mcast`: `dev_mc_seq_*()` dumps multicast hardware addresses.
  - Registration is per network namespace via `dev_proc_ops` and `dev_mc_net_ops`.
- Dependencies:
  - `seq_file`, procfs helpers, RCU iteration over net devices and `packet_type` lists, `softnet_data`, wireless extension proc init/exit.
- Integration role: user-space observability surface for classic networking proc files; tied into namespace lifecycle with `register_pernet_subsys()`.
- Risks:
  - Mixed iteration domains in `ptype_seq_*()` are easy to misread: per-device `ptype_all`, per-netns `ptype_all`/`ptype_specific`, then global `ptype_base`.
  - Output formats are ABI-like text interfaces; field order changes would break consumers.
- Study notes:
  - `softnet_stat` deliberately prints CPU id as `seq->index` because offline CPUs are skipped.
  - `dev_seq_from_index()` uses ifindex-based walking rather than list position, so device churn semantics matter.

## `sources/bpf-next/net/core/net-sysfs.c`
- Purpose: sysfs class implementation for network devices plus per-queue sysfs objects and tunables.
- Important symbols/config:
  - Deadlock-aware locking: `sysfs_rtnl_lock()` is the key design point; it breaks kernfs active protection before taking RTNL to avoid unregister/read ABBA deadlocks.
  - Device attributes: macros `NETDEVICE_SHOW_*`; handlers for `carrier`, `speed`, `duplex`, `mtu`, `flags`, `tx_queue_len`, `gro_flush_timeout`, `napi_defer_hard_irqs`, `ifalias`, `group`, `proto_down`, `threaded`, physical-port attrs, statistics group.
  - RX queue sysfs: `rx_queue_*()`, optional RPS controls `rps_cpus` and `rps_flow_cnt`.
  - TX queue sysfs: `netdev_queue_*()`, `traffic_class`, `tx_timeout`, optional XPS controls and BQL group.
  - Device class and namespace integration: `net_class`, `netdev_register_kobject()`, `netdev_unregister_kobject()`, owner changes across netns.
- Dependencies:
  - sysfs/kobject/class APIs, RTNL, per-netns ownership, `netdev_lock`, runtime PM, RPS/XPS/BQL feature configs, OF lookup, namespace ops.
- Integration role: primary sysfs ABI for `/sys/class/net/*` and `/sys/class/net/*/queues/*`; also creates namespace-aware queue kobjects.
- Risks:
  - Queue kobject re-add/remove races are explicitly handled; stale initialized kobjects return `-EAGAIN`.
  - Many stores gate on capabilities, but different handlers use `capable()` vs `ns_capable()`, which matters for namespace behavior.
  - Attribute visibility depends on ops/config (`ethtool_ops`, `ndo_get_phys_port_*`, wireless support, `CONFIG_RPS/XPS/BQL`).
- Study notes:
  - This file is both ABI plumbing and synchronization logic; `sysfs_rtnl_lock()` is the most important implementation detail.
  - Queue ownership propagation matters when moving devices across network namespaces with different owning user namespaces.

## `sources/bpf-next/net/core/net-sysfs.h`
- Purpose: small public header for net core sysfs/kobject entry points.
- Important symbols/config:
  - Declares lifecycle helpers: `netdev_kobject_init()`, `netdev_register_kobject()`, `netdev_unregister_kobject()`.
  - Declares queue update/ownership helpers: `net_rx_queue_update_kobjects()`, `netdev_queue_update_kobjects()`, `netdev_change_owner()`.
  - Exposes `rps_default_mask_mutex` and `DECLARE_STATIC_KEY_FALSE(skb_defer_disable_key)`.
- Dependencies: relies on `struct net_device`/`struct net`; intended for other net core code, not user-space.
- Integration role: thin interface layer used by other core networking code to create/remove sysfs objects without including the full implementation.
- Risks:
  - Minimal header, but exported globals (`rps_default_mask_mutex`, static key declaration) are synchronization-sensitive cross-file contracts.
- Study notes:
  - The header confirms `net-sysfs.c` is not private-only; queue sysfs management is a shared subsystem.

## `sources/bpf-next/net/core/net-traces.c`
- Purpose: single compilation unit that instantiates and exports networking tracepoints.
- Important symbols/config:
  - `#define CREATE_TRACE_POINTS` before including `trace/events/*` headers causes tracepoint definitions to be emitted here.
  - Exports GPL tracepoints for bridge, page_pool-conditioned events, neighbor events (`neigh_update`, `neigh_timer_handler`, etc.), skb free, NAPI, TCP/UDP, and socket readiness.
- Dependencies:
  - Trace event headers under `trace/events/`, config guards like `CONFIG_BRIDGE` and `CONFIG_PAGE_POOL`.
- Integration role: consolidates tracepoint definitions so other networking units only include declarations; exported symbols allow modules/BPF/tracing infrastructure to hook these points.
- Risks:
  - Mostly build/linkage sensitive rather than algorithmic; misplacing `CREATE_TRACE_POINTS` or duplicate definitions would break tracing.
- Study notes:
  - Neighbor tracepoints exported here line up directly with calls in `neighbour.c`, making this file part of the observability ABI.

## `sources/bpf-next/net/core/net_namespace.c`
- Purpose: core network-namespace lifecycle manager, including per-net subsystem registration, generic per-net storage, nsid mappings, cloning, cleanup, and rtnetlink NSID APIs.
- Important symbols/config:
  - Global structures: `pernet_list`, `net_namespace_list`, `net_rwsem`, `pernet_ops_rwsem`, `init_net`.
  - Generic storage: `net_alloc_generic()`, `net_assign_generic()`, `register_pernet_operations()`, `net_generic_ids`.
  - Namespace creation/teardown: `preinit_net()`, `setup_net()`, `copy_net_ns()`, `__put_net()`, `cleanup_net()`, `net_passive_dec()`.
  - NSID management: `alloc_netid()`, `__peernet2id()`, `peernet2id_alloc()`, `get_net_ns_by_id()`, rtnetlink handlers `rtnl_net_newid/getid/dumpid`.
  - Proc-ns hooks under `CONFIG_NET_NS`: `netns_operations`.
- Dependencies:
  - RCU, workqueues, IDR/IDA, namespace core (`ns_common`, proc ns), user namespaces and ucounts, rtnetlink, netns generic storage, optional keys support.
- Integration role: foundational namespace infrastructure every per-net subsystem plugs into via `register_pernet_subsys()` / `register_pernet_device()`.
- Risks:
  - Cleanup ordering is delicate: namespaces are removed from global lists, NSID links are unhashed, pernet exits run in reverse order, then RCU barriers and final frees happen.
  - `pernet_ops_rwsem` and `net_rwsem` have distinct scopes; mixing them incorrectly would corrupt init/exit ordering.
  - Generic storage resizing relies on the rule that once `net->gen->ptr[id]` is published it does not change.
- Study notes:
  - This file is the best place to understand the kernel’s per-net registration contract and reverse-order teardown semantics.
  - The `first_device` split between “subsys” and “device” registrations controls init ordering across namespace bring-up.

## `sources/bpf-next/net/core/net_test.c`
- Purpose: KUnit coverage for two net-core primitives: skb GSO segmentation behavior and IP tunnel flag bitmap compatibility helpers.
- Important symbols/config:
  - GSO test matrix: `enum gso_test_nr`, `struct gso_test_case`, `cases[]`, `gso_test_func()`.
  - Helpers construct synthetic SKBs with linear data, page frags, and `frag_list` chains; validates segment lengths, headers, and `segs->prev`.
  - Tunnel flag tests: `struct ip_tunnel_flags_test`, `ip_tunnel_flags_test[]`, `ip_tunnel_flags_test_run()` validate `ip_tunnel_flags_is_be16_compat()`, conversion to/from `__be16`.
  - Registered as `kunit_suite` named `net_core`.
- Dependencies:
  - KUnit, `linux/skbuff.h`, `net/ip_tunnels.h`, page allocator, GSO feature flags like `NETIF_F_GSO_PARTIAL`.
- Integration role: regression tests for low-level networking helpers that are hard to reason about from protocol-level tests alone.
- Risks:
  - Coverage is targeted, not exhaustive; comments note a known TODO for non-uniform frag-list with SG.
  - Test expectations encode historical bugfixes by commit reference, so behavior changes here may represent ABI-like regressions in skb semantics.
- Study notes:
  - The case table is the most useful reading surface; it documents intended segmentation behavior more clearly than `skb_segment()` internals do.
  - Tunnel-flag tests are especially about compatibility constraints when flags are serialized into legacy `__be16`.

## `sources/bpf-next/net/core/netclassid_cgroup.c`
- Purpose: implements the `net_cls` cgroup subsystem state and classid propagation into socket cgroup metadata.
- Important symbols/config:
  - State conversion helpers: `css_cls_state()`, exported `task_cls_state()`.
  - CSS lifecycle: `cgrp_css_alloc()`, `cgrp_css_online()`, `cgrp_css_free()`.
  - Runtime propagation: `update_classid_sock()`, `update_classid_task()`, `cgrp_attach()`, `write_classid()`.
  - Exposes one legacy cgroup control file: `classid`.
- Dependencies:
  - cgroup core, task iteration, fd-table walking via `iterate_fd()`, socket/file conversion, `sock_cgroup_set_classid()`.
- Integration role: bridges cgroup policy to networking classification by rewriting `sk_cgrp_data` on existing sockets and inheriting parent classids for new cgroup states.
- Risks:
  - Updating existing sockets is potentially expensive; batching (`UPDATE_CLASSID_BATCH`) deliberately drops task lock periodically to avoid long stalls.
  - Only thread-group leaders are scanned, assuming shared file tables make per-thread traversal redundant.
- Study notes:
  - This is narrow, legacy-oriented code: one small cgroup controller with a lot of operational cost concentrated in descriptor iteration.

## `sources/bpf-next/net/core/netdev-genl-gen.c`
- Purpose: auto-generated generic-netlink family definition and attribute policies for the `netdev` YNL spec.
- Important symbols/config:
  - Range validators for page-pool ids/ifindex and NAPI defer IRQs.
  - Shared nested policies: `netdev_lease_nl_policy`, `netdev_page_pool_info_nl_policy`, `netdev_queue_id_nl_policy`.
  - Per-command policies and `genl_split_ops` entries for device, page-pool, queue, NAPI, qstats, DMA-buf bind, and queue-create commands.
  - `netdev_nl_family` defines family metadata, multicast groups, `parallel_ops`, and per-socket private storage hooks.
- Dependencies:
  - Generic netlink core, `<uapi/linux/netdev.h>`, `netdev_netlink.h`, config guards `CONFIG_PAGE_POOL` and `CONFIG_PAGE_POOL_STATS`.
- Integration role: generated ABI glue between the YAML netlink spec and manually implemented command handlers such as `netdev_nl_dev_get_doit()`.
- Risks:
  - Since it is generated, manual edits are not durable; spec changes must flow through regeneration.
  - Policy correctness is the key safety property here; handler bugs would live elsewhere.
- Study notes:
  - This file is mostly schema-to-kernel translation. For behavior, pair each op entry with the implementation named in the function pointer.

## `sources/bpf-next/net/core/netdev-genl-gen.h`
- Purpose: generated header declaring the `netdev` generic-netlink family, shared policies, and handler prototypes.
- Important symbols/config:
  - Extern declarations for nested policies used by generated/handwritten code.
  - Prototypes for all `netdev_nl_*` do/dump handlers.
  - Multicast-group enum and exported `netdev_nl_family`.
  - Socket private init/destroy hook declarations.
- Dependencies: generic netlink headers, UAPI `linux/netdev.h`, and `netdev_netlink.h`.
- Integration role: compile-time contract between generated family wiring and the actual handler implementation units.
- Risks:
  - Like the `.c` twin, this is regeneration-owned surface; divergence from the YAML spec would produce compile or ABI drift.
- Study notes:
  - Useful mainly as an index of supported commands and the handler names that implement them.
