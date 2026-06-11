## `sources/bpf-next/drivers/s390/net/qeth_core_sys.c`
- Purpose: implements common `qeth` sysfs device attributes and groups for card state, port/queue/buffer settings, recovery triggers, isolation, switch attributes, hw trap control, and batching (`blkt`) timers.
- Important symbols/configuration: `DEVICE_ATTR(...)` instances feed `qeth_dev_group`, `qeth_dev_extended_group`, and `qeth_dev_blkt_group`; helpers like `qeth_dev_blkt_store()`, `qeth_get_bufsize_str()`, and store paths enforce value parsing and policy.
- Dependencies: tightly coupled to `struct qeth_card`, `card->qdio`, `card->options`, `card->info`, `card->dev`, and many core helpers/macros from `qeth_core.h` such as `IS_IQD`, `IS_LAYER3`, `qeth_schedule_recovery()`, `qeth_setup_discipline()`, and `qeth_setadpparms_set_access_ctrl()`.
- Integration role: exposes runtime and offline configuration knobs to user space; some writes only update cached software state, others synchronously program hardware if reachable.
- Risks: many stores require `CARD_STATE_DOWN`; lock discipline varies (`conf_mutex` vs `discipline_mutex`), so behavior depends on caller path; `performance_stats` zeroes per-queue/card stats without extra queue-local locking; `layer2` replaces the netdevice object mid-configuration, so lifetime assumptions matter.
- Study notes: the file is the common sysfs surface shared by both layer-2 and layer-3 disciplines, while discipline-specific groups are added elsewhere.

## `sources/bpf-next/drivers/s390/net/qeth_ethtool.c`
- Purpose: provides `ethtool_ops` for qeth statistics, queue/channel tuning, coalescing, ring parameters, tunables, driver info, and advertised link modes.
- Important symbols/configuration: `txq_stats[]` and `card_stats[]` define exported stat layout via offsets into `struct qeth_out_q_stats` and `struct qeth_card_stats`; `qeth_ethtool_ops` wires all handlers.
- Dependencies: uses `dev->ml_priv` as `struct qeth_card *`, queue arrays in `card->qdio.out_qs`, `netdev_priv(dev)` for `struct qeth_priv`, and kernel ethtool helpers like `ethtool_sprintf()`, `ethtool_op_get_ts_info()`, and link mode bit helpers.
- Integration role: maps qeth internal counters and queue controls onto standard Linux ethtool ABI; IQD devices get most of the coalescing and timestamp support.
- Risks: stat extraction assumes offsets point to `u64` fields; queue-count-based loops trust `card->qdio.no_out_queues` and non-NULL `out_qs`; `set_channels()` has hardware/policy constraints that reject reductions while running on IQD.
- Study notes: `qeth_set_ethtool_link_modes()` is policy-heavy and synthesizes supported/advertised modes from already-populated `card->info.link_info`, rather than querying PHY state here.

## `sources/bpf-next/drivers/s390/net/qeth_l2.h`
- Purpose: declares the layer-2 public interface and the small MAC-cache structure shared inside the L2 implementation.
- Important symbols/configuration: `qeth_l2_attr_groups[]`, BridgePort helpers (`qeth_bridgeport_*`), VNIC characteristic helpers (`qeth_l2_vnicc_*`), `struct qeth_mac`, and inline `qeth_bridgeport_is_in_use()`.
- Dependencies: extends `qeth_core.h` types and constants, especially `struct qeth_card` option fields for BridgePort and VNICC state.
- Integration role: separates L2 discipline internals from common/core code and the sysfs module.
- Risks: `qeth_bridgeport_is_in_use()` treats several software flags as authoritative, so stale cached state can affect feature gating.
- Study notes: `struct qeth_mac` stores a 2-bit `disp_flag`; later code uses it as a small state machine for deferred MAC programming.

## `sources/bpf-next/drivers/s390/net/qeth_l2_main.c`
- Purpose: implements the qeth layer-2 discipline: MAC/VLAN programming, TX header formatting, RX mode maintenance, BridgePort support, VNIC characteristics, switchdev/bridge learning_sync, async notification handling, and netdev setup/online lifecycle.
- Important symbols/configuration: exported `qeth_l2_discipline`; dual netdev op tables (`qeth_l2_iqd_netdev_ops`, `qeth_l2_osa_netdev_ops`); BridgePort command builders/callbacks; VNICC query/set helpers; `qeth_addr_change_event()` and `qeth_bridge_state_change()` for async control events.
- Dependencies: extensive reliance on `qeth_core.h` helpers for IPA command allocation/send, queueing, feature detection, recovery state, and adapter metadata; integrates with `switchdev`, bridge notifiers, CHSC PNSO operations, and workqueues.
- Integration role: this is the main L2 behavior engine, sitting between qeth core transport/QDIO handling and Linux netdevice/bridge infrastructure; sysfs code in `qeth_l2_sys.c` mostly delegates here.
- Risks: many behaviors are asynchronous and stateful (`rx_mode_work`, delayed notification workers, bridge notifier refcounting); BridgePort, VNICC, and learning_sync are explicitly mutually exclusive and gated by cached flags; notifier/work paths rely on careful refcounting and lock ordering (`sbp_lock`, RTNL, RCU, device refs).
- Study notes: three major sub-systems are intertwined here: ordinary L2 netdevice behavior, BridgePort host notification, and VNIC characteristics recovery/persistence across offline/online transitions.

## `sources/bpf-next/drivers/s390/net/qeth_l2_sys.c`
- Purpose: exposes layer-2-specific sysfs controls for BridgePort role/state/host notification/promiscuous reflection and VNIC characteristic booleans/timeouts.
- Important symbols/configuration: `qeth_l2_attr_groups[]` contains a bridgeport group and a `vnicc` subgroup; `qeth_l2_vnicc_sysfs_attr_to_char()` maps attribute names to VNICC bitmasks.
- Dependencies: depends on L2 helpers from `qeth_l2.h` and shared card state/locks from `qeth_core.h`; store paths commonly take `conf_mutex` and/or `sbp_lock`.
- Integration role: user-visible control plane for the L2 features implemented in `qeth_l2_main.c`.
- Risks: feature availability is dynamic and exposed as `"n/a"` strings rather than hard errors in many show paths; BridgePort and VNICC stores rely on mutual exclusion logic in `qeth_bridgeport_allowed()` and can return `-EBUSY` if the other subsystem is active.
- Study notes: bridge sysfs presents human-readable strings, while VNICC mostly uses `0/1` booleans; behavior differs between unsupported hardware and temporarily blocked configuration.

## `sources/bpf-next/drivers/s390/net/qeth_l3.h`
- Purpose: declares layer-3 address/IP takeover abstractions and the exported L3 helper surface.
- Important symbols/configuration: `enum qeth_ip_types`, `struct qeth_ipaddr`, `struct qeth_ipato_entry`, inline init/match/hash helpers, and exported sysfs group pointer `qeth_l3_attr_groups[]`.
- Dependencies: uses `qeth_core.h` plus Linux IPv6 hashing/comparison helpers and `linux/hashtable.h`.
- Integration role: provides the common address model used by L3 runtime code and sysfs configuration code.
- Risks: `qeth_l3_addr_match_all()` intentionally assumes the caller already matched by protocol/address; misuse would make equality checks incomplete.
- Study notes: NORMAL/VIPA/RXIP are handled uniformly in one address structure, with `ref_counter`, `disp_flag`, and `ipato` driving lifecycle and takeover semantics.

## `sources/bpf-next/drivers/s390/net/qeth_l3_main.c`
- Purpose: implements the qeth layer-3 discipline: IP address registration/recovery, multicast RX-mode syncing, routing mode programming, IPA assist startup, special ARP ioctls, L3 TX header construction, notifier-driven IPv4/IPv6 address tracking, and online/offline lifecycle.
- Important symbols/configuration: exported `qeth_l3_discipline`; address-table helpers (`qeth_l3_add_ip()`, `qeth_l3_delete_ip()`, `qeth_l3_recover_ip()`); ARP query/modify code; `qeth_l3_fill_header()`/`qeth_l3_xmit()` for packet formatting; IP notifier registration in module init/exit.
- Dependencies: heavy use of `qeth_core` transport/helpers, Linux IPv4/IPv6/device notifier APIs, neighbour/dst lookup, VLAN helpers, and AF_IUCV support.
- Integration role: this is the L3 counterpart to `qeth_l2_main.c`, translating Linux address/routing state into qeth IPA commands and TX metadata.
- Risks: address bookkeeping is split across `ip_htable` and `rx_mode_addrs`; online/offline recovery depends on `disp_flag` conventions; ARP query parsing walks variable-length firmware payloads and is easy to get wrong; notifier paths mix synchronous IPv4 handling with queued IPv6 work.
- Study notes: IP takeover (`ipato`) is software-side tagging that changes the flags sent in later SETIP commands; `sniffer`, CQ/HSUID, and IQD-specific behavior materially change what packets and assists are allowed.

## `sources/bpf-next/drivers/s390/net/qeth_l3_sys.c`
- Purpose: implements L3 sysfs controls for routing mode, sniffer mode, HSUID, IP takeover policy/lists, VIPA addresses, and RXIP addresses.
- Important symbols/configuration: `QETH_DEVICE_ATTR` macro standardizes device attrs; exported `qeth_l3_attr_groups[]` contains base, `ipa_takeover`, `vipa`, and `rxip` groups.
- Dependencies: delegates most real work to `qeth_l3_*` helpers and shared locking/state in `struct qeth_card`; uses kernel IP parsers `in4_pton()`/`in6_pton()`.
- Integration role: user-facing configuration API for the L3 discipline’s software-maintained routing/takeover/address state.
- Risks: several stores are offline-only (`sniffer`, `hsuid`, `ipato_enable`); `qeth_l3_parse_ipatoe()` mutates the passed buffer despite a `const char *` signature; parsing and deletion rely on exact textual address/mask matches.
- Study notes: VIPA and RXIP sysfs operations are thin wrappers around the common `qeth_l3_modify_rxip_vipa()` path, differing mainly by type and multicast validation.

## `sources/bpf-next/drivers/s390/net/smsgiucv.c`
- Purpose: core z/VM IUCV special-message driver that accepts `*MSG` paths, receives EBCDIC messages, and dispatches them to registered prefix callbacks.
- Important symbols/configuration: global callback list protected by `smsg_list_lock`; exported `smsg_register_callback()` / `smsg_unregister_callback()`; `smsg_handler` with `path_pending` and `message_pending`.
- Dependencies: uses IUCV APIs, `machine_is_vm()`, CP commands via `cpcmd()`, EBCDIC conversion macros, and a synthetic `device_driver` on `iucv_bus`.
- Integration role: common broker layer for other modules such as `smsgiucv_app.c`; also enables/disables SMSG delivery in z/VM during module init/exit.
- Risks: callback invocation happens while holding `smsg_list_lock`, so callbacks must not sleep and must stay lightweight; duplicate prefix registrations are not prevented; received buffer uses `GFP_ATOMIC | GFP_DMA`.
- Study notes: message matching is simple prefix compare on `buffer + 8`, after stripping sender from the first 8 bytes.

## `sources/bpf-next/drivers/s390/net/smsgiucv.h`
- Purpose: tiny public header for the special-message callback API.
- Important symbols/configuration: `SMSGIUCV_DRV_NAME` and the two callback registration prototypes.
- Dependencies: none beyond standard C declarations.
- Integration role: shared contract between the core `smsgiucv` driver and consumer modules.
- Risks: API surface does not describe callback context; users must infer atomic/non-sleeping constraints from implementation.
- Study notes: intentionally minimal; all semantics live in `smsgiucv.c`.

## `sources/bpf-next/drivers/s390/net/smsgiucv_app.c`
- Purpose: registers for `APP`-prefixed SMSGs and re-emits them to user space as uevents carrying sender, prefix, and message text.
- Important symbols/configuration: `SMSG_PREFIX`, optional `sender` module parameter filter, `struct smsg_app_event`, queued work item `smsg_event_work`, and `smsg_app_callback()`.
- Dependencies: depends on `smsgiucv` callback API, IUCV bus device allocation, workqueues, and VM-only execution via `machine_is_vm()`.
- Integration role: adapter layer from low-level special-message delivery to hotplug-style userspace notification.
- Risks: queued events allocate both list nodes and concatenated env buffers in atomic context; sender filtering is strict string equality after uppercasing module parameter; long SMSGs directly enlarge `SMSG_TEXT=` payload.
- Study notes: callback remains atomic-safe by only queueing work; actual `kobject_uevent_env()` emission is deferred to process context.

## `sources/bpf-next/drivers/s390/scsi/Makefile`
- Purpose: build recipe for the s390 SCSI driver subset shown here.
- Important symbols/configuration: `zfcp-objs := ...` enumerates all objects linked into `zfcp.o`; `obj-$(CONFIG_ZFCP) += zfcp.o` gates compilation on kernel config.
- Dependencies: assumes the listed source files provide one composite module/object.
- Integration role: defines link composition and therefore ABI/internal symbol visibility within the zfcp driver.
- Risks: object order can matter for initcalls or local symbol resolution only indirectly, but the file itself is straightforward.
- Study notes: this subset only shows a few of the listed compilation units; many called helpers are expected in the omitted objects.

## `sources/bpf-next/drivers/s390/scsi/zfcp_aux.c`
- Purpose: module entry/exit, init-device parameter parsing, adapter/port allocation and teardown, low-memory pool setup, status-read refill scheduling, and core adapter/port object lifetime management for zfcp.
- Important symbols/configuration: module param `device`; caches `zfcp_fsf_qtcb_cache` and `zfcp_fc_req_cache`; `zfcp_adapter_enqueue()`, `zfcp_adapter_unregister()`, `zfcp_adapter_release()`, and `zfcp_port_enqueue()`.
- Dependencies: integrates with CCW, FC transport, workqueues, mempools, debugfs-style zfcp tracing, QDIO setup, ERP thread setup, and sysfs attribute groups from other zfcp units.
- Integration role: foundational constructor/destructor layer beneath the CCW driver and higher FC/SCSI logic.
- Risks: `zfcp_allocate_low_mem_buffers()` allocates several pools in sequence, so cleanup correctness is critical; `zfcp_free_low_mem_buffers()` visibly omits `adapter->pool.gid_pn_req`, suggesting a leak risk in this subset; `zfcp_adapter_enqueue()` collapses many failure cases to `ERR_PTR(-ENOMEM)`, losing original error detail.
- Study notes: `init_device=` supports boot-time auto-online/add-unit flow by parsing `busid,wwpn,lun` and driving existing runtime helpers.

## `sources/bpf-next/drivers/s390/scsi/zfcp_ccw.c`
- Purpose: CCW bus binding for zfcp, including online/offline transitions, hotplug notifications, shutdown, and adapter refcount helpers.
- Important symbols/configuration: `zfcp_ccw_driver`; `zfcp_ccw_adapter_by_cdev()` / `zfcp_ccw_adapter_put()` serialize `kref` access under `zfcp_ccw_adapter_ref_lock`; `zfcp_ccw_activate()` coordinates reopen and port scan timing.
- Dependencies: depends on adapter lifecycle helpers from `zfcp_aux.c`, ERP logic, FC scan helpers, request-list helpers, and the CCW common I/O layer.
- Integration role: bus-facing control plane that instantiates and drives zfcp adapters in response to CIO events.
- Risks: removal/offline paths walk and splice port/unit lists under locks, so ordering is subtle; several notify events trigger asynchronous ERP shutdown/reopen and rely on external workers to converge cleanly.
- Study notes: `zfcp_ccw_set_online()` intentionally forces a port scan even when normal auto-rescan policy might suppress one.

## `sources/bpf-next/drivers/s390/scsi/zfcp_dbf.c`
- Purpose: implements zfcp debug feature areas and trace-record formatting for HBA/FSF, SAN, SCSI, recovery, and payload dumps.
- Important symbols/configuration: module params `dbfsize` and `dbflevel`; per-adapter `struct zfcp_dbf`; helpers like `zfcp_dbf_hba_fsf_res()`, `zfcp_dbf_san_req()/res()`, `zfcp_dbf_scsi_common()`, and `zfcp_dbf_rec_trig()`.
- Dependencies: uses s390 debug infrastructure (`debug_register`, `debug_event`, views/levels), zfcp request/QTCB structures, scatterlists, FC CT payload structures, and adapter state from other zfcp units.
- Integration role: observability layer for diagnosing firmware responses, SAN traffic, recovery actions, and SCSI failures without changing fast-path logic.
- Risks: payload tracing carefully caps and fragments records, but depends on correct length calculations from firmware/QDIO metadata; many trace helpers copy raw protocol payloads, so malformed lengths would be dangerous if upstream validation is weak.
- Study notes: `zfcp_dbf_san_res_cap_len_if_gpn_ft()` is a specialized safeguard to avoid dumping oversized name-server `GPN_FT` responses past the last valid entry, showing that debug ABI volume is actively managed.
