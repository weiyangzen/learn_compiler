## `sources/bpf-next/net/core/xdp.c`
- Purpose: core XDP runtime support for RX queue registration, XDP memory-model registration, frame/buffer return paths, XDP-to-SKB conversion, metadata kfunc registration, and per-device XDP feature flag updates.
- Important symbols:
  - RXQ lifecycle: `__xdp_rxq_info_reg()`, `xdp_rxq_info_unreg()`, `xdp_rxq_info_reg_mem_model()`, `xdp_rxq_info_attach_page_pool()`.
  - Memory registry: global `mem_id_pool`, `mem_id_ht`, `__xdp_reg_mem_model()`, `xdp_reg_mem_model()`, `xdp_unreg_mem_model()`, `mem_allocator_disconnect()`.
  - Return/conversion paths: `__xdp_return()`, `xdp_return_frame*()`, `xdp_return_buff()`, `xdp_build_skb_from_buff()`, `xdp_build_skb_from_zc()`, `__xdp_build_skb_from_frame()`, `xdp_convert_zc_to_xdp_frame()`.
  - BPF ABI hooks: `bpf_xdp_metadata_rx_*()` kfunc stubs, `xdp_metadata_kfunc_set`, `bpf_dev_bound_kfunc_id()`.
  - Feature flags: `xdp_set_features_flag*()`, redirect-target helpers.
- Dependencies/configuration: relies on `page_pool`, `xsk` buffer pool support, `rhashtable`, `ida`, RCU, BTF kfunc registration, NAPI/page-pool helpers, and `CONFIG_PAGE_POOL` for some zero-copy SKB conversion paths.
- Integration role: sits between NIC drivers, XDP BPF programs, page-pool/XSK allocators, and the normal SKB stack. It also exposes many GPL symbols used by drivers and other net/core components.
- Risks/study notes:
  - Memory-ID lifecycle is concurrency-heavy: lazy hash-table init, cyclic ID reuse, RCU-delayed free, and page-pool callback-driven disconnect all interact.
  - `xdp_unreg_mem_model()` does a direct lookup and `page_pool_destroy()` for `MEM_TYPE_PAGE_POOL`; correctness depends on the registry remaining consistent.
  - Metadata kfunc bodies here are default `-EOPNOTSUPP` stubs; the visible role is ABI registration and device-bound identification, not implementation.
  - Frame-return code distinguishes page-pool/shared/order0/XSK ownership precisely; this file is central for understanding XDP buffer ownership rules.

## `sources/bpf-next/net/dcb/Kconfig`
- Purpose: enables the Data Center Bridging subsystem via `CONFIG_DCB`.
- Important configuration: `config DCB` is a `bool`, default `n`; help text documents PG/ETS and PFC support exposed through rtnetlink.
- Dependencies/integration: this is the feature gate for the `net/dcb` objects built below.
- Risks/study notes: no dependency clauses are visible here, so enablement policy is intentionally broad and relies on runtime driver capability checks elsewhere.

## `sources/bpf-next/net/dcb/Makefile`
- Purpose: builds the DCB subsystem objects.
- Important symbols/configuration: `obj-y += dcbnl.o dcbevent.o`.
- Integration role: `dcbnl.o` provides rtnetlink/UAPI handling; `dcbevent.o` provides notifier fanout.
- Risks/study notes: nothing conditional is visible in this file; Kconfig is the effective on/off switch.

## `sources/bpf-next/net/dcb/dcbevent.c`
- Purpose: exports a small atomic notifier chain for DCB events.
- Important symbols: `dcbevent_notif_chain`, `register_dcbevent_notifier()`, `unregister_dcbevent_notifier()`, `call_dcbevent_notifiers()`.
- Dependencies: standard kernel notifier infrastructure; exported for other networking code.
- Integration role: decouples DCB APP-table changes from consumers that need event callbacks.
- Risks/study notes: `call_dcbevent_notifiers()` is not exported here, so visible external API is registration/unregistration; event emission appears internal to this subsystem.

## `sources/bpf-next/net/dcb/dcbnl.c`
- Purpose: implements the DCB rtnetlink control plane for legacy CEE and IEEE DCBX operations, including GET/SET/DEL commands, device notifications, and software-maintained APP/rewrite tables.
- Important symbols/configuration:
  - UAPI validation: many `nla_policy` tables (`dcbnl_rtnl_policy`, `dcbnl_ieee_policy`, nested PFC/PG/BCN/APP policies).
  - Netlink dispatch: `reply_funcs[]`, `dcb_doit()`, `dcbnl_newmsg()`, `rtnl_msg_handler` registration in `dcbnl_init()`.
  - Driver-facing ops use `netdev->dcbnl_ops` extensively for state/capability/ETS/PFC/QCN/apptrust/reload-like operations.
  - Software fallback state: global `dcb_app_list`, `dcb_rewr_list`, protected by `dcb_lock`; helpers like `dcb_setapp()`, `dcb_ieee_setapp()`, `dcb_setrewr()`, lookup/mask-map builders.
  - Notifications: `dcbnl_ieee_notify()`, `dcbnl_cee_notify()`, and `call_dcbevent_notifiers()` on APP updates.
- Dependencies: rtnetlink/netlink core, `linux/dcbnl.h` UAPI, per-driver `dcbnl_ops`, and the local DCB event notifier chain.
- Integration role: this is the ABI boundary for userspace DCB management and the fallback in-kernel store when a driver does not fully own APP/rewrite tables.
- Risks/study notes:
  - The file is a large monolith with repeated parse/fill patterns; study by command family (`state`, `PFC`, `PG`, `BCN`, `IEEE`, `CEE`, `app`, `feature flags`) rather than linearly.
  - Visible asymmetry: `dcbnl_flush_dev()` only clears `dcb_app_list`, not `dcb_rewr_list`; with only this file visible, rewrite entries appear able to outlive `NETDEV_UNREGISTER`.
  - Many setters report success by echoing an error code attribute (`nla_put_u8(..., ret)` or `0`) rather than transactional rollback; partial driver-side changes may already have happened before a later step fails.
  - `dcb_getapp()` returns `0` both for “not found” and the invalid-priority bitmap case in comments; callers must understand that ambiguity.

## `sources/bpf-next/net/devlink/Makefile`
- Purpose: builds the devlink subsystem core and subfeatures.
- Important symbols/configuration: object list includes `core.o`, `netlink.o`, `dev.o`, `port.o`, `sb.o`, `dpipe.o`, `resource.o`, `param.o`, `region.o`, `health.o`, `trap.o`, `rate.o`, `linecard.o`, `sh_dev.o`, plus generated netlink code.
- Integration role: shows devlink is split into lifecycle/core, netlink transport, and feature modules.
- Risks/study notes: ordering hints matter conceptually: `core.o` and `netlink.o` underpin most of the exported surface.

## `sources/bpf-next/net/devlink/core.c`
- Purpose: owns global devlink instance lifecycle, xarray indexing, registration state, refcounting/RCU release, namespace handling, and nested-devlink relationship infrastructure.
- Important symbols:
  - Global registries: `devlinks` xarray, `devlink_rels` xarray, `DEVLINK_REGISTERED`/`DEVLINK_REL_IN_USE` marks.
  - Lifetime/refcount: `devlink_try_get()`, `devlink_put()`, `devlink_release()`, `__devlink_alloc()`, `devlink_free()`.
  - Registration: `devl_register()`, `devl_unregister()`, wrappers `devlink_register()`/`devlink_unregister()`.
  - Nested relationships: `struct devlink_rel`, `devlink_rel_nested_in_add()`, `devlink_rel_nested_in_notify()`, delayed work callback.
  - Namespace handling: `devlink_pernet_pre_exit()` reloads devices into `init_net` during netns teardown.
- Dependencies: xarray, RCU work, pernet subsystem registration, generic netlink family from `netlink.c`, and notifier hooks like `devlink_port_netdevice_event`.
- Integration role: foundational infrastructure used by the rest of devlink; other files assume the lock/refcount/registered-state model defined here.
- Risks/study notes:
  - Relationship cleanup/notification is deferred work plus xarray marks plus refcounts; that path is easy to misread without tracking `DEVLINK_REL_IN_USE`.
  - `devl_register()` marks the instance registered before notifications; consumers must use the lock plus `devl_is_registered()` discipline shown here.
  - Namespace exit forces driver reload into `init_net`; that is a strong semantic contract for drivers implementing reload.
  - Allocation permits “index-only” instances with no backing `struct device`, using `dev_name_index` as synthetic identity.

## `sources/bpf-next/net/devlink/dev.c`
- Purpose: implements major devlink generic-netlink operations for device objects: enumeration, reload, eswitch config, info/version reporting, flash update, selftests, and top-level notify flows.
- Important symbols:
  - Device NL serialization: `devlink_nl_fill()`, `devlink_nl_get_doit()`, dump helpers, `devlink_notify_*()`.
  - Reload machinery: invalid combination table, `devlink_reload()`, stats update helpers, `devlink_nl_reload_doit()`.
  - Feature-specific handlers: eswitch get/set, info get, flash update, compat helpers, selftests get/run.
  - Nested-devlink support: `devl_nested_devlink_set()` ties child devlinks into parent notifications.
- Dependencies: `devl_internal.h`, driver `devlink_ops`, firmware loader, generic netlink, reload/resource/rate helpers from sibling modules.
- Integration role: user-visible control surface for a devlink instance after `core.c` has created and registered it.
- Risks/study notes:
  - Reload semantics are strict: driver must implement `reload_down`/`reload_up`, must report `actions_performed`, and namespace migration is only allowed for `DRIVER_REINIT`.
  - Visible bug risk: in `devlink_nl_reload_doit()`, if a destination netns is acquired and rejected because the action is not `DRIVER_REINIT`, the early return does not visibly `put_net(dest_net)`.
  - Stats arrays encode action/limit pairs linearly; understanding `stat_idx = limit * __DEVLINK_RELOAD_ACTION_MAX + action` is key to decoding the ABI payload.
  - Flash component validation uses the driver’s own `info_get()` callback as a component-name discovery mechanism before flashing.

## `sources/bpf-next/net/devlink/devl_internal.h`
- Purpose: internal shared header for devlink core/submodules: central `struct devlink`, registration/assertion macros, netlink helpers, dump state, and cross-module prototypes.
- Important symbols/configuration:
  - `struct devlink`: xarrays for ports/params/snapshots/nested relations; many feature lists; lock/refcount/RCU-work; reload stats; embedded flexible `priv`.
  - Registration model: `DEVLINK_REGISTERED`, `ASSERT_DEVLINK_REGISTERED()`, `ASSERT_DEVLINK_NOT_REGISTERED()`, `devl_is_registered()`.
  - Netlink plumbing: `devlink_nl_put_handle()`, notify helpers, `struct devlink_nl_dump_state`, `devlink_get_from_attrs_lock()`, `devlink_nl_dumpit()`.
  - Reload contract: `devlink_reload_supported()`, `devlink_reload_actions_valid()`, `devlink_reload()`.
- Dependencies: generic netlink, rtnetlink, xarray, RDMA headers, networking namespaces, and generated `netlink_gen.h`.
- Integration role: this header is the glue between `core.c`, `netlink.c`, `dev.c`, `dpipe.c`, `health.c`, `linecard.c`, and other devlink feature files.
- Risks/study notes:
  - The comments define the subsystem’s most important concurrency rule: before registration, instance setup is private; after registration, user and driver access are concurrent.
  - `DEVLINK_RELOAD_STATS_ARRAY_SIZE` depends on enum-style `__MAX` constants; consumers in `dev.c` index this as a flattened matrix.
  - `devlink_nl_put_handle()` makes `BUS_NAME` + `DEV_NAME` + `INDEX` the canonical user ABI handle tuple.

## `sources/bpf-next/net/devlink/dpipe.c`
- Purpose: devlink dpipe support for describing packet-processing tables, headers, matches/actions, entries, and counter toggles over generic netlink.
- Important symbols:
  - Built-in headers: exported `devlink_dpipe_header_ethernet`, `_ipv4`, `_ipv6` and their field arrays.
  - Serialization helpers: `devlink_dpipe_match_put()`, `devlink_dpipe_action_put()`, `devlink_dpipe_table_put()`, `devlink_dpipe_entry_put()`, header/field dump helpers.
  - Multi-message dumping: `devlink_dpipe_tables_fill()`, `devlink_dpipe_entries_fill()`, `devlink_dpipe_headers_fill()`.
  - Registration APIs: `devl_dpipe_headers_register()`, `devl_dpipe_table_register()`, `devl_dpipe_table_unregister()`, `devl_dpipe_table_resource_set()`.
- Dependencies: devlink netlink family, driver-provided `devlink_dpipe_table_ops`, RCU list iteration, and generic NL multipart replies.
- Integration role: exposes hardware pipeline metadata/entries to userspace while letting drivers register tables and headers at runtime.
- Risks/study notes:
  - Table/header/entry dumps are manually chunked across multipart replies; drivers need to make `*_dump()` callbacks restart-safe enough for this transport style.
  - `devlink_dpipe_table_find()` uses RCU iteration and lockdep-based assumptions; caller locking context matters.
  - Counter enablement can be internal or externally controlled via `counter_control_extern`; `counters_set_update()` is the visible sync hook into driver state.

## `sources/bpf-next/net/devlink/health.c`
- Purpose: implements devlink health reporters, automated dump/recovery behavior, reporter netlink ABI, and the structured formatted-message (`devlink_fmsg`) transport used for diagnostics and dumps.
- Important symbols:
  - Reporter lifecycle: `devl_health_reporter_create()/destroy()`, port variants, lookup helpers.
  - Report/recover flow: `devlink_health_report()`, `devlink_health_reporter_recover()`, `devlink_health_reporter_state_update()`, `devlink_health_reporter_recovery_done()`.
  - Dump support: `devlink_health_do_dump()`, `devlink_health_dump_clear()`, NL dump/doit handlers.
  - Formatted messages: `struct devlink_fmsg`, `devlink_fmsg_*` nest/value/pair APIs, `devlink_fmsg_snd()`, `devlink_fmsg_dumpit()`.
- Dependencies: generic netlink, tracepoints, devlink notify infrastructure, and reporter ops callbacks from drivers.
- Integration role: gives drivers a standard health-reporting contract with counters, state, automatic remediation policy, and structured diagnostic export.
- Risks/study notes:
  - Recovery policy is stateful: `graceful_period`, `burst_period`, `last_recovery_ts`, `auto_recover`, and `auto_dump` together decide whether new reports trigger recovery or are aborted.
  - Stored dumps are single-instance per reporter (`dump_fmsg`); dump retrieval defends against trampling via `dump_ts`.
  - `devlink_fmsg` enforces special rules for binary payloads (`putting_binary`); the nested-array protocol is easy to misuse.
  - This file mixes user-triggered netlink operations with autonomous report-time behavior, so state changes can originate from both paths.

## `sources/bpf-next/net/devlink/linecard.c`
- Purpose: implements devlink linecard objects, their netlink representation, supported-type inventory, provisioning/unprovisioning state machine, and optional nested-devlink attachment.
- Important symbols:
  - Core objects: `struct devlink_linecard`, `struct devlink_linecard_type`.
  - Netlink: `devlink_nl_linecard_fill()`, GET/SET handlers, dump helper, register/unregister notifications.
  - State transitions: `devlink_linecard_type_set()/unset()`, `devlink_linecard_provision_set()/clear()/fail()`, `activate()/deactivate()`.
  - Lifecycle: `devl_linecard_create()`, `devl_linecard_destroy()`, supported-types init/fini.
- Dependencies: devlink lock plus per-linecard `state_lock`, devlink relationship APIs from `core.c`, generic netlink family.
- Integration role: models pluggable or provisionable linecards beneath a devlink instance and optionally links them to nested child devlinks.
- Risks/study notes:
  - Provisioning is explicitly asynchronous-capable: ops may complete later, and helper setters update visible state/notifications afterward.
  - State transitions are guarded by `state_lock`, not the devlink instance lock alone; both layers matter.
  - Visible inconsistency: `devlink_linecard_nested_dl_set()` is documented as attach/detach with `NULL` meaning detach, but the implementation unconditionally calls `devlink_rel_nested_in_add()` and does not handle `NULL`.
  - Error paths intentionally collapse failed unprovision/provision back to `UNPROVISIONED`, which simplifies future operations but may hide intermediate failure detail in state.

## `sources/bpf-next/net/devlink/netlink.c`
- Purpose: generic-netlink transport layer for devlink: family registration, pre/post-doit object lookup/locking, dump iteration, notification multicasts, and per-socket notification filtering.
- Important symbols:
  - Family definition: `devlink_nl_family`, multicast groups, socket-private filter storage.
  - Notify filter: `devlink_nl_notify_filter_set_doit()`, `devlink_obj_desc_match()`, `devlink_nl_notify_filter()`.
  - Object lookup/locking: `devlink_get_from_attrs_lock()`, `devlink_nl_pre_doit*()`, `devlink_nl_post_doit*()`.
  - Dump core: `devlink_nl_dumpit()`, single-instance vs iterator dump helpers.
  - Nested handles: `devlink_nl_put_nested_handle()`.
- Dependencies: generic netlink core, `devlinks` registry from `core.c`, port lookup helpers, namespace ID translation via `peernet2id_alloc()`.
- Integration role: this file is the common front door for most devlink commands implemented in sibling files.
- Risks/study notes:
  - Handle resolution supports either `INDEX` or `BUS_NAME`+`DEV_NAME`; the synthetic `DEVLINK_INDEX_BUS_NAME` path maps `DEV_NAME` back to numeric index.
  - Notification filtering is per-socket and RCU-protected; emitted objects carry a compact `devlink_obj_desc` so listeners can subscribe narrowly.
  - Visible message-building bug risk: in `devlink_nl_put_nested_handle()`, failure of `nla_put_s32(... DEVLINK_ATTR_NETNS_ID ...)` returns directly without canceling the open nested attribute.
  - The pre/post-doit helpers centralize locking/refcount discipline; most command files rely on `info->user_ptr[0/1]` being set up here.
