## `sources/bpf-next/net/devlink/trap.c`
- Purpose: core devlink trap subsystem for packet traps, trap groups, and trap policers; handles registration, netlink get/set/dump, notifications, per-CPU stats, and runtime reporting.
- Important symbols: `devlink_trap_item`, `devlink_trap_group_item`, `devlink_trap_policer_item`; `devlink_nl_trap*_fill/get/set*`; `devl_traps_register/unregister`, `devl_trap_groups_register/unregister`, `devl_trap_policers_register/unregister`; `devlink_trap_report`.
- Dependencies/integration: relies heavily on `devlink->ops` callbacks (`trap_init`, `trap_action_set`, `trap_group_set`, `trap_policer_set`, counter getters, etc.), generic netlink helpers, per-CPU stats APIs, RCU grace period on trap unregister, and tracepoint `trace_devlink_trap_report`.
- Configuration/data role: embeds generic trap/group tables (`devlink_trap_generic[]`, `devlink_trap_group_generic[]`) that validate ID/name/type consistency for generic ABI-visible traps.
- Risks/study notes: trap actions are mutable only for drop traps; group action fallback iterates per trap and has no rollback on mid-sequence failure; trap unregister disables all traps then waits with `synchronize_rcu()` to avoid in-flight packets; group registration must precede trap registration, and policers must exist before groups linking to them.

## `sources/bpf-next/net/devres.c`
- Purpose: device-managed helpers for `net_device` allocation and registration.
- Important symbols: `devm_alloc_etherdev_mqs`, `devm_register_netdev`, `devm_free_netdev`, `devm_unregister_netdev`.
- Dependencies/integration: uses Linux devres (`devres_alloc/add/find/free`) plus standard netdev APIs (`alloc_etherdev_mqs`, `register_netdev`, `unregister_netdev`, `free_netdev`).
- Configuration/data role: `struct net_device_devres` stores the managed `ndev` pointer for cleanup and matching.
- Risks/study notes: `devm_register_netdev()` explicitly requires the netdev itself to be devres-managed by the same device; otherwise it warns and returns `-EINVAL`. This file only provides managed allocation for Ethernet netdevs, not arbitrary `alloc_netdev*` patterns.

## `sources/bpf-next/net/dns_resolver/Kconfig`
- Purpose: build-time switch for the DNS resolver key type.
- Important symbols/config: `config DNS_RESOLVER`, `tristate`, `depends on KEYS`.
- Dependencies/integration: intended for CIFS/AFS-style kernel DNS lookups through the keyring/request-key path and a userspace helper.
- Risks/study notes: feature is unavailable without the key subsystem; help text ties behavior to `/sbin/dns.resolver` and `request-key.conf`, so runtime usefulness depends on userspace even when built.

## `sources/bpf-next/net/dns_resolver/Makefile`
- Purpose: object composition for the DNS resolver module.
- Important symbols/config: `obj-$(CONFIG_DNS_RESOLVER) += dns_resolver.o`, `dns_resolver-y := dns_key.o dns_query.o`.
- Dependencies/integration: builds a single `dns_resolver` module from the key-type implementation and the query entrypoint.
- Risks/study notes: no optional sub-objects here; all functionality is tied directly to `CONFIG_DNS_RESOLVER`.

## `sources/bpf-next/net/dns_resolver/dns_key.c`
- Purpose: defines the `dns_resolver` key type, parses payloads returned by userspace, and creates the dedicated cache keyring/credentials used for DNS lookups.
- Important symbols: `dns_resolver_preparse`, `dns_resolver_cmp`, `dns_resolver_read`, `key_type_dns_resolver`, `init_dns_resolver`, `exit_dns_resolver`, global `dns_resolver_cache`.
- Dependencies/integration: built on the kernel key subsystem, `user_key_payload`, `request_key` conventions, `keys/dns_resolver-type.h`, and local debug helpers from `internal.h`.
- Payload handling: supports normal NUL-terminated string answers with `#key=value` options and binary server-list payloads beginning with a zero marker; recognizes `dnserror=<errno>` and stores it in `prep->payload.data[dns_key_error]`.
- Risks/study notes: payload parsing is strict; server lists only accept content type `DNS_PAYLOAD_IS_SERVER_LIST` and version `1`; `dnserror` is constrained to `1..511`; negative lookup/server-list status can force a short expiry when the caller did not set one; description matching is case-insensitive and ignores a trailing dot, which matters for cache hit behavior.

## `sources/bpf-next/net/dns_resolver/dns_query.c`
- Purpose: exported kernel API to resolve DNS data through the `dns_resolver` key type and userspace upcalls.
- Important symbols: `dns_query`.
- Dependencies/integration: depends on `dns_resolver_cache` from `dns_key.c`, `request_key_net`, `key_validate`, `user_key_payload_locked`, and optional invalidation via `key_invalidate`.
- Behavior: constructs a description of form `[type:]name`, runs `request_key_net()` under the special cache credentials, checks cached DNS error payloads, optionally copies the result into caller-owned memory, and returns result length or a negative error.
- Risks/study notes: rejects empty names, names shorter than 3 or longer than 255, and empty query types; `_result` memory ownership is on the caller; `invalidate=true` drops cache reuse after the read.

## `sources/bpf-next/net/dns_resolver/internal.h`
- Purpose: private shared definitions for the DNS resolver sources.
- Important symbols: payload slots `dns_key_data` / `dns_key_error`, extern `dns_resolver_cache`, extern `dns_resolver_debug`, debug macros `kdebug`, `kenter`, `kleave`.
- Dependencies/integration: included by both `dns_key.c` and `dns_query.c`.
- Risks/study notes: debugging is runtime-gated by `dns_resolver_debug`; payload slot numbering is an internal ABI between preparse/read/query paths.

## `sources/bpf-next/net/dsa/Kconfig`
- Purpose: build-time configuration for the DSA core and its tagging protocol drivers.
- Important symbols/config: `NET_DSA` menuconfig plus many `NET_DSA_TAG_*` tristates; core selects `GRO_CELLS`, `NET_SWITCHDEV`, `PHYLINK`, `NET_DEVLINK`.
- Dependencies/integration: DSA core requires `INET` and `NETDEVICES`, with bridge/HSR compatibility constraints; tag drivers are selected independently by switch drivers.
- Configuration role: enumerates supported tag formats and some shared helper configs like `NET_DSA_TAG_BRCM_COMMON` and `NET_DSA_TAG_DSA_COMMON`.
- Risks/study notes: runtime capabilities depend heavily on which taggers are enabled; some source-level compatibility paths are guarded with `IS_ENABLED()` checks against these symbols.

## `sources/bpf-next/net/dsa/Makefile`
- Purpose: build wiring for DSA core objects, tag drivers, and stubs.
- Important symbols/config: `dsa_core-y`, per-tagger `obj-$(CONFIG_NET_DSA_TAG_*)`, `obj-y := stubs.o` when `CONFIG_NET_DSA` is set, and `CFLAGS_trace.o := -I$(src)`.
- Dependencies/integration: the core aggregates conduit/devlink/netlink/port/switch/tag/user logic into `dsa_core.o`; tag drivers remain separate modules/objects.
- Risks/study notes: `stubs.o` is always built alongside DSA to support built-in callers; trace compilation depends on the local include path override.

## `sources/bpf-next/net/dsa/conduit.c`
- Purpose: manages the CPU-facing conduit netdev used by a DSA tree, including setup/teardown, ethtool aggregation, MTU/promiscuity handling, LAG use, and sysfs tagger switching.
- Important symbols: `dsa_conduit_setup/teardown`, `dsa_conduit_lag_setup/teardown`, `__dsa_conduit_hwtstamp_validate`, sysfs attribute `tagging`.
- Dependencies/integration: uses `dsa_port`, switch-tree/tagger state, sysfs, ethtool ops, device links, netdev LAG helpers, and tag driver lookup/change via `dsa_tree_change_tag_proto`.
- Behavior: wraps the original conduit ethtool ops, appends DSA-port stats/strings with `sXX_pXX_` prefixes, forces conduit promiscuity when taggers need it, adjusts MTU for tag overhead, and exposes a writable `dsa/tagging` attribute.
- Risks/study notes: setup mutates MTU/promiscuity before sysfs creation and must unwind carefully; tagger change uses module references that must be balanced; PTP hardware timestamping is explicitly denied on the conduit when any switch port in the tree supports it directly.

## `sources/bpf-next/net/dsa/conduit.h`
- Purpose: public prototypes for conduit lifecycle and validation helpers.
- Important symbols: `dsa_conduit_setup`, `dsa_conduit_teardown`, `dsa_conduit_lag_setup`, `dsa_conduit_lag_teardown`, `__dsa_conduit_hwtstamp_validate`.
- Dependencies/integration: consumed by DSA core and stub wiring.
- Risks/study notes: no state here; interface boundaries show conduit management is a first-class DSA core concern.

## `sources/bpf-next/net/dsa/devlink.c`
- Purpose: adapts DSA switch operations to the generic devlink API and manages DSA devlink object/port lifecycle.
- Important symbols: `dsa_devlink_ops`, `dsa_port_devlink_setup/teardown`, `dsa_switch_devlink_alloc/free/register/unregister`, exported wrappers for params/resources/regions.
- Dependencies/integration: delegates almost all functionality to `ds->ops->devlink_*` callbacks; uses `devlink_port_*`, `devlink_alloc/free`, `devl_*` resource helpers.
- Behavior: initializes one devlink instance per switch and one devlink port per DSA port, with port flavour derived from DSA port type and `switch_id` derived from the tree index.
- Risks/study notes: most methods are optional and return `-EOPNOTSUPP`; resource registration helpers take `devl_lock`, so caller-visible behavior assumes devlink locking discipline.

## `sources/bpf-next/net/dsa/devlink.h`
- Purpose: exported prototypes for DSA devlink lifecycle helpers.
- Important symbols: `dsa_port_devlink_setup/teardown`, `dsa_switch_devlink_alloc/free/register/unregister`.
- Dependencies/integration: used from DSA core setup/teardown.
- Risks/study notes: no data structures here; the narrow API reflects that the main policy lives in `devlink.c`.

## `sources/bpf-next/net/dsa/dsa.c`
- Purpose: main DSA core for topology discovery, tree/switch/port lifecycle, CPU-port/tagger selection, conduit setup, workqueue management, and module init/exit.
- Important symbols: global `dsa_tree_list`, `dsa2_mutex`, `dsa_owq`; tree helpers (`dsa_tree_*`), switch registration (`dsa_register_switch`, `dsa_unregister_switch`, `dsa_switch_shutdown`), bridge/LAG mapping helpers, and module init registering packet handler, notifier, and rtnl link ops.
- Dependencies/integration: ties together `conduit`, `devlink`, `netlink`, `port`, `switch`, `tag`, `user`, OF/platform-data parsing, raw notifiers, MDIO, and RTNL.
- Behavior: parses topology from DT or platform data, builds `dsa_switch_tree`/`dsa_port` objects, sets routing tables from `link` phandles, enforces one tag protocol per tree, sets up switches before ports and conduits, and tears everything down in reverse order.
- Risks/study notes: setup ordering is critical; tree setup can return success-but-incomplete when DSA links are not all discoverable yet; bridge numbering is limited by `BITS_PER_LONG`; changing tag protocol is blocked while user/conduit interfaces are up; shutdown explicitly unlinks user devices from conduits to avoid reboot deadlocks on netdev refs.

## `sources/bpf-next/net/dsa/dsa.h`
- Purpose: internal cross-file declarations for DSA core services.
- Important symbols: helpers for bridge numbering, LAG mapping, conduit state propagation, tag protocol changes, and work scheduling.
- Dependencies/integration: shared by conduit/port/switch/core code.
- Risks/study notes: the API surface highlights major shared abstractions: switch trees, bridges, conduits, and LAG identity.

## `sources/bpf-next/net/dsa/netlink.c`
- Purpose: RTNL link-kind support for DSA-specific link attributes.
- Important symbols: `dsa_link_ops`, `dsa_changelink`, `dsa_fill_info`, `dsa_policy`.
- Dependencies/integration: uses `IFLA_DSA_CONDUIT` to report/change which conduit a DSA user netdev uses, delegating the real work to `dsa_user_change_conduit`.
- Risks/study notes: validation is intentionally minimal here; only the ifindex lookup is checked locally, so policy/error detail comes from lower layers.

## `sources/bpf-next/net/dsa/netlink.h`
- Purpose: extern declaration for the DSA rtnl link ops.
- Important symbols: `dsa_link_ops`.
- Dependencies/integration: used at module init/exit and possibly by other DSA internals.
- Risks/study notes: trivial header; useful mainly to locate the netlink entrypoint.

## `sources/bpf-next/net/dsa/port.c`
- Purpose: per-port control plane for DSA, covering STP/MST state, enable/disable, bridge/LAG membership, VLAN filtering, host/fabric FDB/MDB/VLAN propagation, HSR, phylink, conduit migration, and tag_8021q notifications.
- Important symbols: `dsa_port_set_state`, `dsa_port_enable/disable`, `dsa_port_bridge_join/leave`, `dsa_port_lag_join/leave`, `dsa_port_vlan_filtering`, `dsa_port_change_conduit`, `dsa_shared_port_link_register_of`, `dsa_port_phylink_create`, `dsa_port_tag_8021q_vlan_add/del`.
- Dependencies/integration: drives `dsa_tree_notify`/`dsa_broadcast`, bridge/switchdev APIs, phylink, OF parsing, HSR helpers, user-netdev helpers, and driver ops in `ds->ops`.
- Behavior: maintains refcounted `dsa_bridge` and `dsa_lag` objects, syncs bridge attributes into hardware, manages standalone vs bridged VLAN filtering, migrates conduit-affined host/VLAN state, and validates shared-port firmware descriptions with an explicit compatibility whitelist for legacy DTs.
- Risks/study notes: several operations have multi-step rollback paths, especially conduit migration; global VLAN filtering can reject mixed bridge settings; bridge leave/reset logic is careful because bridge core does not emit every state transition DSA needs; the shared-port DT workaround table is explicitly legacy-only and important for bring-up analysis.

## `sources/bpf-next/net/dsa/port.h`
- Purpose: declarations for per-port DSA services.
- Important symbols: prototypes for bridge/LAG/FDB/MDB/VLAN/MRP/HSR/phylink/tag_8021q/conduit functions.
- Dependencies/integration: central include for other DSA implementation files.
- Risks/study notes: breadth of prototypes mirrors how much cross-file behavior is port-centric.

## `sources/bpf-next/net/dsa/stubs.c`
- Purpose: exports a global indirection table for DSA functionality needed by code that may be built-in while DSA is modular.
- Important symbols: `const struct dsa_stubs *dsa_stubs`.
- Dependencies/integration: paired with `dsa_register_stubs()` / `dsa_unregister_stubs()` in `dsa.c`.
- Risks/study notes: behavior depends entirely on runtime initialization; callers must tolerate `dsa_stubs == NULL`.

## `sources/bpf-next/net/dsa/switch.c`
- Purpose: event-dispatch layer between DSA tree notifiers and per-switch driver callbacks, with refcounted bookkeeping for shared-port FDB/MDB/VLAN state and LAG FDBs.
- Important symbols: `dsa_switch_event`, `dsa_tree_notify`, `dsa_broadcast`, `dsa_switch_register_notifier`, plus many `dsa_switch_*` handlers and `dsa_port_do_*` helpers.
- Dependencies/integration: built around raw notifier chains in each `dsa_switch_tree`, driver ops (`port_fdb_*`, `port_mdb_*`, `port_vlan_*`, `lag_*`, bridge, MTU, tag proto), and trace hooks in `trace.h`.
- Behavior: translates `DSA_NOTIFIER_*` events into per-switch or cross-chip operations, refcounting shared CPU/DSA-port state so multiple users/paths can share hardware entries without premature deletion.
- Risks/study notes: notifier handlers frequently short-circuit on `-EOPNOTSUPP`; shared-port bookkeeping must stay balanced across add/del paths; VLAN updates with `vlan->changed` are intentionally suppressed on shared ports to avoid refcount skew.

## `sources/bpf-next/net/dsa/switch.h`
- Purpose: shared notifier definitions for DSA tree-wide events.
- Important symbols: `DSA_NOTIFIER_*` enum and payload structs such as `dsa_notifier_bridge_info`, `dsa_notifier_fdb_info`, `dsa_notifier_vlan_info`, `dsa_notifier_tag_proto_info`, `dsa_notifier_conduit_state_info`.
- Dependencies/integration: consumed by `port.c`, `switch.c`, and other DSA internals.
- Risks/study notes: these structs are the internal event ABI of the DSA core; understanding them is key to following cross-chip propagation.

## `sources/bpf-next/net/dsa/tag.c`
- Purpose: DSA tag-driver registry plus the receive-path entrypoint for packets arriving on conduits.
- Important symbols: `dsa_pack_type`, `dsa_switch_rcv`, `dsa_tag_drivers_register/unregister`, `dsa_tag_driver_get_by_name`, `dsa_tag_driver_get_by_id`, `dsa_tag_driver_put`.
- Dependencies/integration: uses packet handler registration on `ETH_P_XDSA`, metadata-dst hardware port mux support, tagger `rcv` callbacks, timestamp deferral via `ds->ops->port_rxtstamp`, GRO cells, and user-netdev helpers.
- Behavior: demuxes packets either by metadata port mux or by tag parser, restores Ethernet context, optionally software-untags VLANs, updates RX stats, and delivers to GRO unless timestamp handling defers completion.
- Risks/study notes: callers must drop module refs via `dsa_tag_driver_put`; receive-path drops packets when no conduit `dsa_ptr` is installed or tag parsing fails; metadata HW port mux bypasses the normal tagger receive callback.

## `sources/bpf-next/net/dsa/tag.h`
- Purpose: inline helpers and registration macros for DSA tagging protocols.
- Important symbols: `dsa_tag_protocol_overhead`, `dsa_conduit_find_user`, `dsa_software_vlan_untag`, `dsa_xmit_port_mask`, `dsa_strip_etype_header`, `dsa_alloc_etype_header`, tag-driver module registration macros.
- Dependencies/integration: shared by DSA core and individual tagger implementations; reaches into bridge VLAN helpers, HSR, and user-port state.
- Behavior: provides common RX/TX header manipulation, user-port lookup, software VLAN untagging policies, HSR-aware transmit port masks, and modalias-based auto-load helpers.
- Risks/study notes: the file documents a known FIXME in VLAN-unaware bridge untagging, where the private VID is incorrectly assumed to equal the bridge PVID; that is an explicit correctness caveat worth tracking when studying tagger/bridge interactions.
