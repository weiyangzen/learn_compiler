## `sources/bpf-next/net/core/dev.h`
- Purpose: internal `net/core` header for netdevice management, locking, address/rx-mode helpers, queue config, NAPI configuration, and per-device runtime tunables that are not part of broader public headers.
- Important symbols: `sd_flow_limit` and `netdev_flow_limit_table_len` for flow-limit bookkeeping; scoped lock iteration helpers like `for_each_netdev_lock_scoped`; name management via `netdev_name_node`; MTU/carrier/group/proto-down/XDP change entry points; inline setters for GSO/GRO limits and NAPI timing/threading knobs.
- Concurrency model: many fields are explicitly accessed locklessly and paired with `READ_ONCE` / `WRITE_ONCE`; `netif_set_up()` conditionally takes `netdev_lock()` depending on `netdev_need_ops_lock()`. The scoped iteration macros rely on cleanup handlers from `<linux/cleanup.h>`.
- Integration role: this is the glue header shared by `dev_api.c`, `dev_ioctl.c`, `dev_addr_lists.c`, and other `net/core` code paths. It centralizes declarations for deferred RX mode sync, name changes, hwtstamp helpers, queue lease/memory-provider hooks, and NAPI-wide config propagation.
- Configuration gates: `CONFIG_PROC_FS`, `CONFIG_NET_SHAPER`, `CONFIG_DEBUG_NET`, and `CONFIG_BPF_SYSCALL` switch between real implementations and stubs.
- Risks/study notes: the inline bulk setters for NAPI config iterate over `max(num_rx_queues, num_tx_queues)` and write `netdev->napi_config[i]`, so correctness depends on that array being provisioned for the max queue count. Several APIs are “ops lock compatible” variants, suggesting an ongoing migration in netdevice locking semantics.

## `sources/bpf-next/net/core/dev_addr_lists.c`
- Purpose: implements hardware address list storage and synchronization for netdevices, covering primary device addresses plus secondary unicast and multicast lists.
- Core data structure logic: address entries live in both an RCU list and an rbtree keyed by `addr` and `type`. Helpers like `__hw_addr_add_ex()`, `__hw_addr_del_entry()`, and `__hw_addr_lookup()` maintain refcounts, `global_use`, `synced`, and `sync_cnt`.
- Sync model: `__hw_addr_sync*()` / `__hw_addr_unsync*()` synchronize logical software lists to device/hardware state, while `__hw_addr_sync_dev()` and `__hw_addr_ref_sync_dev()` call driver callbacks. `sync_cnt` tracks hardware-installed state separately from logical references.
- Async RX-mode path: `__dev_set_rx_mode()` either updates inline or queues work via `rx_mode_work`. For drivers with `ndo_set_rx_mode_async`, the code snapshots UC/MC lists, lets the driver mutate snapshots, then reconciles deltas back into the real lists with `__hw_addr_list_reconcile()`.
- Integration role: primary device address APIs (`dev_addr_init`, `dev_addr_flush`, `dev_addr_add`, `dev_addr_del`, `dev_addr_mod`) are used by core device lifecycle; UC/MC APIs (`dev_uc_*`, `dev_mc_*`) are the netdevice-facing list management layer; `netif_rx_mode_sync()` is the bridge that forces deferred async RX-mode work to complete synchronously when userspace-visible atomicity matters.
- Dependencies: uses RTNL for primary device address changes, `netif_addr_lock[_bh]()` for UC/MC list protection, notifier calls for `NETDEV_CHANGEADDR`, workqueues for deferred RX-mode uploads, and the tracker API for queued netdev references.
- Risks/study notes: `dev_addr_check()` protects the invariant that `dev->dev_addr` points into the first list entry, so direct writes to `dev->dev_addr` corrupt rbtree ordering. Snapshot/reconcile logic intentionally tolerates concurrent add/remove races, but it is subtle: stale entries can be reinserted solely to ensure later hardware unsync.

## `sources/bpf-next/net/core/dev_addr_lists_test.c`
- Purpose: KUnit coverage for address list semantics, especially refcount/sync interactions and the newer snapshot/reconcile path used by async RX-mode updates.
- Test harness: allocates and registers a dummy Ethernet device in `dev_addr_test_init()`, stores per-test state in `dev_addr_test_priv`, and uses callback shims `dev_addr_test_sync()` / `dev_addr_test_unsync()` to record which synthetic addresses were pushed to or removed from “hardware”.
- Main coverage areas: basic `dev_addr_set`/`eth_hw_addr_set`; add/delete semantics for primary addresses; refusal to delete the main address when it is the only reference; exclusive UC add behavior; and a series of snapshot tests covering concurrent removal, re-add during unsync, and independent address churn.
- Integration role: validates invariants of `dev_addr_lists.c` without needing a real driver. The snapshot tests specifically document intended behavior of `__hw_addr_list_snapshot()` plus `__hw_addr_list_reconcile()`.
- Dependencies/config: KUnit infrastructure, RTNL locking in tests, `alloc_etherdev()`/`register_netdev()`, and the exported-for-KUnit helpers from the implementation.
- Risks/study notes: several assertions rely on the synthetic-address convention “all bytes equal and first byte < 31”. The benchmark is marked `KUNIT_CASE_SLOW` and measures snapshot overhead for 1024 UC entries, useful for performance regression tracking rather than correctness.

## `sources/bpf-next/net/core/dev_api.c`
- Purpose: thin exported wrappers around internal `netif_*` operations, adding the appropriate netdevice locking and a few sequencing guarantees for callers outside the deepest core.
- Important symbols: `dev_change_name`, `dev_set_alias`, `dev_change_flags`, `dev_set_group`, `dev_set_mac_address_user`, `dev_change_net_namespace`, `dev_change_carrier`, `dev_change_tx_queue_len`, `dev_change_proto_down`, `dev_open`, `dev_close`, `dev_eth_ioctl`, `dev_set_mtu`, `dev_disable_lro`, `dev_set_promiscuity`, `dev_set_allmulti`, `dev_set_mac_address`, `dev_xdp_propagate`, `netdev_state_change`, `dev_set_threaded`.
- Integration role: this is the stable call-in layer used by ioctl/netlink/user-facing paths. The wrappers standardize whether a path takes `netdev_lock_ops()` or `netdev_lock()`, and whether it must also force deferred RX-mode work via `netif_rx_mode_sync()`.
- Concurrency details: most functions serialize through `netdev_lock_ops()`. `dev_set_mac_address_user()` additionally takes `dev_addr_sem`. `dev_change_flags()`, `dev_set_promiscuity()`, and `dev_set_allmulti()` explicitly sync RX mode before releasing the ops lock.
- Dependencies: includes only `linux/netdevice.h`, `net/netdev_lock.h`, and internal `dev.h`, showing this file’s role as a minimal API shim over larger internals.
- Risks/study notes: behavior is mostly delegated, so bugs here are likely sequencing bugs. The explicit `netif_rx_mode_sync()` calls are notable because they make async driver RX filter updates appear synchronous to userspace-triggered state changes.

## `sources/bpf-next/net/core/dev_ioctl.c`
- Purpose: implements classic network device ioctl handling, including `ifreq`/`ifconf` dispatch, permission checks, compatibility handling, hardware timestamping ioctls, and driver-private ioctl routing.
- Important symbols: `dev_ifconf()` for `SIOCGIFCONF`; `dev_ifsioc_locked()` for read-only fast-path ioctls under RCU; `dev_ifsioc()` for RTNL-serialized mutating ioctls; `dev_ioctl()` as the public dispatcher; `net_hwtstamp_validate()`, `dev_get_hwtstamp_phylib()`, and `dev_set_hwtstamp_phylib()` for timestamp configuration policy.
- Compatibility/configuration: handles `in_compat_syscall()` for `ifconf` and `ifmap` layout differences; pulls in DSA/phylib/PTP/wext support conditionally through included stubs and helper APIs rather than local `#ifdef`s.
- Integration role: this is the bridge from userspace ioctl ABI to netdevice core APIs in `dev_api.c` and driver `netdev_ops`. It also invokes `dev_load()` to autoload `netdev-*` modules when a named interface is absent.
- Locking/ordering: read-only getters use RCU; mutating requests use `rtnl_net_lock(net)` plus internal per-device ops locks; multicast list mutation ioctls call `netif_rx_mode_sync()` after `dev_mc_add_global()` / `dev_mc_del_global()` to preserve visibility.
- Risks/study notes: hwtstamp code is policy-heavy and easy to regress. It prefers phylib timestamping when present, optionally mirrors requests through the netdev when `see_all_hwtstamp_requests` is set, and may roll back netdev-side config if PHY programming fails. Permission checks differ between global `capable()` and namespace-aware `ns_capable()` depending on command.

## `sources/bpf-next/net/core/devmem.c`
- Purpose: implements dma-buf backed “device memory” bindings for networking, including allocation/free of `net_iov` objects, dmabuf-to-RX-queue binding, TX-path lookup by virtual address, and page-pool memory-provider hooks.
- Core objects: global xarray `net_devmem_dmabuf_bindings`; `net_devmem_dmabuf_binding` lifecycle managed by `percpu_ref`; genpool-backed chunk management with `dmabuf_genpool_chunk_owner`; provider ops `dmabuf_devmem_ops`.
- Binding flow: `net_devmem_bind_dmabuf()` attaches and maps a dma-buf to a DMA device, builds a genpool from DMA SG chunks, creates `net_iov` arrays for each chunk, optionally builds `tx_vec` for `DMA_TO_DEVICE`, allocates a global binding ID, and links the binding into the netlink socket’s binding list.
- Queue integration: `net_devmem_bind_dmabuf_to_queue()` opens a queue memory provider via `netif_mp_open_rxq()` and records the RX queue in `binding->bound_rxqs`; `net_devmem_unbind_dmabuf()` erases the global ID, waits for in-flight lookups with `synchronize_net()`, closes bound RX queues, and kills the ref.
- TX/RX memory-provider integration: `mp_dmabuf_devmem_init()` disables DMA sync in the page pool, `alloc_netmems` allocates page-sized `net_iov`s from the genpool, and `release_netmem` returns them without letting page-pool core free underlying memory.
- Dependencies: dma-buf, genalloc, page-pool internals, RX queue memory-provider APIs, routing/socket state for TX binding validation, and netdev locking assertions during uninstall.
- Risks/study notes: memory ownership is subtle. `binding->dev` can be nulled during uninstall, `tx_vec` exists only for TX bindings, and refcounts must cover net_iovs that survive in the TX path. The implementation assumes PAGE_SIZE chunking and a dense page-indexed `tx_vec`, which simplifies mapping but constrains granularity.

## `sources/bpf-next/net/core/devmem.h`
- Purpose: internal header defining the dma-buf/netdev device-memory binding object and the exported helper surface used by the rest of `net/core`.
- Important symbols: `struct net_devmem_dmabuf_binding`; inline helpers to derive a binding from a `net_iov`, get binding IDs, compute virtual addresses, and manipulate the `percpu_ref`; declarations for bind/unbind/lookup/allocation APIs.
- Configuration gate: under `CONFIG_NET_DEVMEM`, the full API is available. Otherwise the header provides stubbed no-op or `-EOPNOTSUPP` versions so callers can compile cleanly without feature support.
- Integration role: pairs with `devmem.c` and exposes the provider-facing primitives needed by queue/memory-provider code, netlink handlers, and TX/RX users of `net_iov`.
- Dependencies: `netmem.h` and `netdev_netlink.h` provide the `net_iov`, `net_iov_area`, and netlink socket types the binding API is built around.
- Risks/study notes: comments clearly define lifetime rules: the user, page pools, and in-flight `net_iov` users all contribute refs. The `binding->dev` field is explicitly mutex-protected in the struct comment, which matches the uninstall path in `devmem.c`.

## `sources/bpf-next/net/core/drop_monitor.c`
- Purpose: generic-netlink drop monitor module for software and hardware packet drop reporting, supporting summary mode and packet mode.
- Main state/config: global `trace_state`, `monitor_hw`, `net_dm_alert_mode`, `net_dm_trunc_len`, `net_dm_queue_len`, `dm_hit_limit`, `dm_delay`, `dm_hw_check_delta`; per-CPU state in `per_cpu_dm_data` for either summary SKBs / hardware entry buffers or packet queues.
- Software monitoring path: hooks `kfree_skb` and `napi_poll` tracepoints. Summary mode aggregates drop PCs/counts into a per-CPU netlink message. Packet mode clones dropped SKBs, stores drop reason and PC in `NET_DM_SKB_CB`, and later emits full packet-alert messages.
- Hardware monitoring path: when `CONFIG_NET_DEVLINK` support is present, hooks `devlink_trap_report` tracepoints. Summary mode aggregates trap names/counts; packet mode clones trapped SKBs and deep-copies `devlink_trap_metadata`, including optional flow-action cookies and held input devices.
- Userspace interface: generic netlink family `NET_DM` with config, start/stop, config-get, and stats-get commands. `net_dm_mutex` serializes userspace operations; `pre_doit` / `post_doit` enforce it.
- Integration role: ties together tracepoints, netdevice notifier state (`dev->dm_private` for per-device RX drop delta tracking), and generic netlink multicast delivery to userspace consumers of drop alerts.
- Risks/study notes: heavy concurrency and memory-management surface. Per-CPU timers/work queues must be drained before disabling monitoring; packet mode can drop reports when `drop_queue` exceeds `net_dm_queue_len`, tracked via per-CPU dropped stats. Summary mode stores PCs as raw pointers and rejects architectures with `sizeof(void *) > 8`.

## `sources/bpf-next/net/core/dst.c`
- Purpose: protocol-independent destination cache core, including `dst_entry` initialization/allocation/release and metadata-dst helpers.
- Important symbols: `dst_init()`, `dst_alloc()`, `dst_release()`, `dst_release_immediate()`, `dst_dev_put()`, metric COW helpers, blackhole ops, and metadata allocation/free functions.
- Lifetime model: `dst_init()` holds the backing netdevice via `netdev_hold()`, sets default metrics from `dst_default_metrics`, initializes refcounting with `rcuref_init()`, and accounts entries unless `DST_NOCOUNT` is set. `dst_release()` uses RCU-hurried destruction, while `dst_release_immediate()` tears down synchronously.
- Destruction path: `dst_destroy()` invokes protocol-specific `ops->destroy`, releases the tracked device, drops `lwtstate`, frees either via `metadata_dst_free()` or the destination slab cache, and recursively releases XFRM child dsts if present.
- Integration role: foundational infrastructure for routing stacks, XFRM, lwtunnel, and metadata-bearing tunnel/XFRM dst objects. `dst_dev_put()` is the route-side response to interface teardown, switching the dst to the blackhole device and discard handlers.
- Dependencies: dst metrics, netdevice tracker refs, optional XFRM and DST cache support, lwtunnel state, metadata dst types.
- Risks/study notes: `__metadata_dst_init()` calls `dst_init()` with `dev == NULL`, so the surrounding infrastructure must tolerate null devices for metadata dsts. Metric pointer COW logic is lockless and cmpxchg-based; incorrect callers could race if they ignore the read-only contract.

## `sources/bpf-next/net/core/dst_cache.c`
- Purpose: per-CPU cache of resolved `dst_entry` objects plus cached source addresses for fast reuse in softirq context.
- Data model: each per-CPU `dst_cache_pcpu` stores `refresh_ts`, cached `dst`, a `local_lock_t bh_lock`, a `cookie`, and either IPv4 or IPv6 source address state.
- Core logic: `dst_cache_per_cpu_get()` validates refresh age against `dst_cache->reset_ts`, checks obsolescence via `dst->ops->check()` and the cached cookie, drops stale entries, and returns a held reference on success.
- Public API: `dst_cache_get()`, `dst_cache_get_ip4()`, `dst_cache_set_ip4()`, and IPv6 equivalents when enabled; `dst_cache_init()`, `dst_cache_destroy()`, and `dst_cache_reset_now()`.
- Integration role: lightweight helper used by callers that repeatedly route from softirq/BH context and want per-CPU reuse without global contention.
- Dependencies/config: always uses per-CPU allocation and `local_lock`; IPv6 helpers are gated by `CONFIG_IPV6`. The code expects softirq context for get/set paths (`DEBUG_NET_WARN_ON_ONCE(!in_softirq())`).
- Risks/study notes: refresh invalidation is timestamp-based plus dst-cookie-based. Callers outside softirq/BH context would violate assumptions. `dst_cache_reset_now()` eagerly drops all per-CPU cached refs, while ordinary `dst_cache_reset()` only invalidates via timestamp.

## `sources/bpf-next/net/core/failover.c`
- Purpose: generic failover infrastructure that pairs a failover master device with matching slave devices sharing the same permanent MAC, aimed at accelerated datapaths and VF live migration.
- Core objects: global `failover_list` protected by `failover_lock`; each registered `struct failover` stores `ops` and the master `failover_dev`.
- Registration flow: `failover_register()` validates Ethernet type and ops, marks the device with `IFF_FAILOVER`, holds a netdev reference, adds it to the global list, logs registration, and scans existing netdevices in the namespace to attach matching slaves.
- Slave lifecycle: on netdevice notifier events, `failover_slave_register()` finds a matching master by `perm_addr`, registers an RX handler, links the slave as an active-backup upper, sets `IFF_FAILOVER_SLAVE | IFF_NO_ADDRCONF`, and calls optional failover ops. Unregister/link-change/name-change paths mirror that through callbacks.
- Integration role: sits between generic netdevice notifier events and subsystem-specific failover ops supplied by the registering failover driver or module.
- Dependencies: RTNL serialization, netdev upper/lower linkage, RX handler API, MAC matching via `ether_addr_equal`, and `struct failover_ops` callbacks from `<net/failover.h>`.
- Risks/study notes: matching is solely by permanent MAC. In environments with duplicate MACs inside a namespace, pairing would be ambiguous. The code assumes notifier callbacks run under RTNL and uses plain spinlock protection only for the global failover list.

## `sources/bpf-next/net/core/fib_notifier.c`
- Purpose: per-network-namespace FIB notifier infrastructure, letting clients register for consistent dumps plus subsequent route/rule change notifications.
- Main structures: per-net `fib_notifier_net` containing a list of `fib_notifier_ops` providers and an `atomic_notifier_head fib_chain`.
- Provider side: `fib_notifier_ops_register()` duplicates and registers provider ops per namespace; each provider contributes `fib_seq_read()` and `fib_dump()` implementations and is protected by module refs during use.
- Consumer side: `register_fib_notifier()` repeatedly snapshots summed provider sequence numbers, runs provider dumps, and only registers the notifier permanently if the sum is unchanged; retries up to `FIB_DUMP_MAX_RETRIES`.
- Integration role: provides a consistency layer for netlink-like consumers that need an initial dump plus no missed updates, without baking family-specific logic into every FIB provider.
- Dependencies: pernet subsystem registration, atomic notifier chains, RCU-protected provider lists, and provider-owned module references.
- Risks/study notes: consistency is best-effort with bounded retries, so heavy route churn can still return `-EBUSY`. The summed sequence approach assumes provider `fib_seq_read()` values are monotonic and meaningful when aggregated.

## `sources/bpf-next/net/core/fib_rules.c`
- Purpose: generic routing rules engine shared across families, including rule registration, lookup, netlink add/delete/dump, notifier emission, and device-name attachment/detachment.
- Core data path: `fib_rules_lookup()` walks `ops->rules_list` under RCU, applies common selectors (`iif`, `oif`, mark/mask, tunnel ID, l3mdev, UID, ports, proto), handles `FR_ACT_GOTO` chains, delegates family-specific match/action/suppress via `INDIRECT_CALL_MT`, and returns the matched rule with refcounting unless `FIB_LOOKUP_NOREF`.
- Registration/model: `fib_rules_register()` duplicates family ops per namespace after validating required callbacks and `rule_size`; `fib_default_rule_add()` seeds default table rules; unregister cleans rules and frees via RCU.
- Netlink control plane: `fib_newrule()` / `fib_delrule()` parse `FRA_*` attrs with `fib_rule_policy`, build a generic `fib_rule`, let family ops configure/delete specifics, maintain ordered insertion by `pref`, manage unresolved goto targets, emit FIB notifiers, and send rtnetlink notifications via `notify_rule_change()`.
- Device-name integration: rules can match `iifname`/`oifname`; RTNL-side helpers translate them to ifindexes when devices exist, and the netdevice notifier updates/detaches indexes on register/changename/unregister.
- Dependencies/config: integrates with per-net `rules_ops`, rtnetlink registration, FIB notifier infrastructure, `l3mdev`, UID namespaces, tunnel metadata, and family-specific IPv4/IPv6 rule ops. Port-mask and l3mdev support are validated explicitly.
- Risks/study notes: goto handling is subtle. Backward jumps are prohibited, unresolved targets are tracked, and deleting a target rule retargets goto users to the next rule with the same priority or leaves them unresolved. The common matcher uses `READ_ONCE` on interface indexes/flags, reflecting concurrent device attach-detach updates.
