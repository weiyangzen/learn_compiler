## `sources/bpf-next/net/atm/common.c`
- Purpose: core ATM VCC/socket implementation shared by PVC and SVC families: socket lifecycle, connect/send/recv/poll, QoS validation, device notification, module init/exit.
- Important symbols: global `vcc_hash[]` and `vcc_sklist_lock` track live VCC sockets; `vcc_proto` defines `struct proto`; `vcc_create()`, `vcc_connect()`, `vcc_sendmsg()`, `vcc_recvmsg()`, `vcc_poll()` are the common data path; `adjust_tp()`, `check_qos()`, `find_ci()` implement traffic/AAL and VPI/VCI assignment rules.
- Dependencies: relies on ATM device ops from `struct atmdev_ops` (`open`, `close`, `send`, `pre_send`, `change_qos`), protocol initializers from `protocols.h`, PVC/SVC registration helpers, `resources.*` device lookup/mutexes, and signaling helpers for SVC/meta VCC state.
- Integration role: central bridge between Linux socket layer and ATM drivers; PVC/SVC `proto_ops` mostly wrap into this file; module init wires up `proto_register`, PVC/SVC families, `/proc`, and sysfs.
- Risks: heavy lock/refcount sensitivity around `vcc_hash`; `find_ci()` uses static scan cache (`p`, `c`) shared across devices; send path mixes wait queues, socket state flags, and driver callbacks; error unwinding must balance module/device refs.
- Study notes: trace `vcc_create()` -> `vcc_connect()` -> `__vcc_connect()` -> AAL init -> driver `open`; teardown is `vcc_release()`/`vcc_destroy_socket()`. Poll/send readiness depends on `ATM_VF_*` flags plus `sk_wmem_alloc`.

## `sources/bpf-next/net/atm/common.h`
- Purpose: shared ATM socket API surface for the `net/atm` subtree.
- Important symbols: declares common VCC operations, PVC/SVC/sysfs/proc init hooks, `svc_change_qos()`, and `atm_dev_release_vccs()`.
- Dependencies: conditional `atm_proc_*()` stubs behind `CONFIG_PROC_FS`; uses kernel socket and poll types.
- Integration role: thin contract layer between `common.c`, `pvc.c`, `svc.c`, `proc.c`, and callers needing cross-file ATM helpers.
- Risks: header exposes functions with strong state/locking expectations but does not document them; callers must know when socket locking is required.
- Study notes: useful map of subsystem boundaries: common socket ops, family init/exit, proc/sysfs, and SVC-specific QoS hook.

## `sources/bpf-next/net/atm/ioctl.c`
- Purpose: ioctl dispatcher for ATM sockets, including VCC-local ioctls, pluggable ATM backend ioctls, device ioctls, and compat translation.
- Important symbols: `register_atm_ioctl()` / `deregister_atm_ioctl()` manage a module-extensible `ioctl_list`; `do_vcc_ioctl()` handles `SIOCOUTQ`, `SIOCINQ`, signaling daemon attach, backend autoload, `ATM_GETNAMES`, and per-device `atm_dev_ioctl()`.
- Dependencies: uses `resources.c` for `atm_getnames()`/`atm_dev_ioctl()`, `signaling.c` for `sigd_attach()`, and optional `CONFIG_COMPAT` translation structs/APIs.
- Integration role: extension point for modules like PPPoATM; common ioctl entry for both PVC and SVC sockets.
- Risks: compat handling is explicitly described as duplicated/incomplete; `ATMSIGD_CTRL` is security-sensitive because kernel pointers are exposed as opaque tokens; plugin ioctl modules run under a global mutex and dynamic module refs.
- Study notes: read `do_vcc_ioctl()` first, then compat fallback `do_atm_ioctl()`; backend setup is only partially handled here, final backend-specific work is delegated to registered ioctl handlers.

## `sources/bpf-next/net/atm/pppoatm.c`
- Purpose: RFC2364 PPP-over-ATM backend, binding an ATM VCC to the PPP generic channel layer with VC/LLC/autodetect encapsulation.
- Important symbols: `struct pppoatm_vcc` stores wrapped callbacks and PPP channel state; `pppoatm_push()`/`pppoatm_pop()` intercept ATM RX/TX completion; `pppoatm_send()` is the PPP transmit path; `pppoatm_assign_vcc()` installs the backend; `pppoatm_ioctl()` handles `ATM_SETBACKEND`, `PPPIOCGCHAN`, `PPPIOCGUNIT`.
- Dependencies: depends on common ATM VCC send/recv semantics, PPP channel registration APIs, and the generic ATM ioctl extension list.
- Integration role: dynamically attaches on `ATM_SETBACKEND` with backend `ATM_BACKEND_PPP`; reuses existing VCC callbacks and restores them on detach.
- Risks: concurrency is subtle around `inflight`, `BLOCKED`, socket ownership, and tasklet wakeups; autodetect mode mutates encapsulation and MTU after first matching RX frame; lifetime management depends on preserving/restoring old callback pointers and module refs correctly.
- Study notes: key flow is `ATM_SETBACKEND` -> `pppoatm_assign_vcc()` -> PPP channel registration; TX backpressure is packet-count based and intentionally separate from raw `atm_may_send()` limits.

## `sources/bpf-next/net/atm/proc.c`
- Purpose: `/proc/net/atm` implementation for devices, PVCs, SVCs, and generic VCC visibility.
- Important symbols: seq iterators for devices and VCC hash walks; formatters `atm_dev_info()`, `pvc_info()`, `vcc_info()`, `svc_info()`; `atm_proc_dev_register()` exposes per-device `proc_read`.
- Dependencies: consumes `atm_devs` list and `vcc_hash`/`vcc_sklist_lock`; optional per-device `ops->proc_read`; bound to `init_net`.
- Integration role: user-observable diagnostics surface for ATM core/device state; device registration hooks in `resources.c`.
- Risks: VCC iteration holds `vcc_sklist_lock` in read mode across seq operations; printed data comes directly from live objects and can race with teardown if invariants break elsewhere; proc interfaces are global to `init_net`.
- Study notes: `/proc/net/atm/{devices,pvc,svc,vc}` are generated here. `pde_data()` selects family filtering for PVC vs SVC seq views.

## `sources/bpf-next/net/atm/protocols.h`
- Purpose: declares AAL transport initializer entry points.
- Important symbols: `atm_init_aal0()`, `atm_init_aal34()`, `atm_init_aal5()`.
- Dependencies: callers need `struct atm_vcc`; implementations live in `raw.c`.
- Integration role: lets `common.c::__vcc_connect()` select transport behavior by `qos.aal`.
- Risks: none in the header itself; semantics are callback installation into `atm_vcc`.
- Study notes: small but important abstraction boundary between generic VCC connect logic and AAL-specific send/push/pop setup.

## `sources/bpf-next/net/atm/pvc.c`
- Purpose: ATM PVC socket family glue (`PF_ATMPVC`) over the common VCC implementation.
- Important symbols: `pvc_bind()`/`pvc_connect()` route to `vcc_connect()`; `pvc_proto_ops` wires standard socket operations to common helpers; `pvc_create()` restricts support to `init_net`.
- Dependencies: `common.c` provides nearly all real behavior; `resources.h` and kernel socket helpers support registration.
- Integration role: minimal protocol-family wrapper that exposes ATM PVC sockets to userspace.
- Risks: relies on caller-visible partial-bind semantics via `ATM_VF_PARTIAL`; little local validation beyond address family/length.
- Study notes: good example of how thin PVC is compared with SVC: no signaling daemon, no accept/listen complexity, mostly just bind/connect/getname wrappers.

## `sources/bpf-next/net/atm/raw.c`
- Purpose: raw AAL transport implementations for AAL0/AAL3/4/AAL5.
- Important symbols: `atm_push_raw()` queues inbound SKBs to socket receive queue; `atm_pop_raw()` completes TX accounting and wakes writers; `atm_send_aal0()` enforces ATM header/VPI/VCI privilege checks; `atm_init_aal*()` install callbacks into `atm_vcc`.
- Dependencies: used from `common.c` via `protocols.h`; delegates actual TX to driver `send`/`send_bh`.
- Integration role: default transport backend for non-specialized ATM VCCs.
- Risks: AAL0 send path trusts first 32 bits of payload as ATM header and only privileged users may override bound VPI/VCI; push/pop correctness is critical for memory accounting and socket wakeups.
- Study notes: AAL3/4 and AAL5 are nearly identical here; distinction is mostly which driver stats bucket/common QoS limits `common.c` chooses.

## `sources/bpf-next/net/atm/resources.c`
- Purpose: central ATM device registry and generic per-device ioctl/stat/address helpers.
- Important symbols: global `atm_devs` and `atm_dev_mutex`; `atm_dev_register()`/`atm_dev_deregister()` manage device lifetime; `atm_getnames()` returns interface numbers; `atm_dev_ioctl()` dispatches generic ATM/SONET/device-specific ioctls.
- Dependencies: proc/sysfs helpers, address management helpers from `addr.h`, dynamic module loading for `atm-device-%d`.
- Integration role: infrastructure layer underneath common/socket ioctl paths and device exposure.
- Risks: registration/unregistration has multi-step rollback and refcount requirements; `atm_dev_ioctl()` mixes generic commands, capability checks, compat delegation, and driver callbacks; `ATM_GETADDR` style commands use user-supplied lengths.
- Study notes: device deregistration first marks `ATM_DF_REMOVED`, removes from global list, then asynchronously releases VCCs. Stats zeroing uses atomic subtraction against snapshots.

## `sources/bpf-next/net/atm/resources.h`
- Purpose: declarations for ATM device/resource management and proc/sysfs hooks.
- Important symbols: exports `atm_devs`, `atm_dev_mutex`, `atm_getnames()`, `atm_dev_ioctl()`, proc registration helpers, and sysfs registration prototypes.
- Dependencies: `CONFIG_PROC_FS` gates seq/proc declarations vs stubs.
- Integration role: common infrastructure header shared by most ATM source files.
- Risks: like `common.h`, locking/lifetime rules are implicit rather than documented.
- Study notes: this header is the quickest way to identify global ATM device surfaces outside socket/VCC handling.

## `sources/bpf-next/net/atm/signaling.c`
- Purpose: kernel side of ATM SVC signaling-daemon integration (`atmsigd`), including message queueing, control VCC attach, and response processing.
- Important symbols: global `sigd`; `find_get_vcc()` validates user-passed opaque VCC pointers against `vcc_hash`; `sigd_send()` processes daemon replies (`as_okay`, `as_error`, `as_indicate`, `as_close`, `as_modify`, party ops); `sigd_enq2()` builds outbound signaling messages; `sigd_attach()` binds a meta VCC to the fake signaling device.
- Dependencies: depends on VCC hash/lock from common code, SVC socket semantics, and `struct atmsvc_msg` ABI from ATM headers.
- Integration role: mediates between kernel SVC sockets and the userspace signaling daemon through a special ATM VCC.
- Risks: pointer-based protocol ABI is unusual and dangerous; correctness depends on `find_get_vcc()` validation and reference pairing; `sigd` is a global singleton; close/error handling touches multiple flags and wakeups.
- Study notes: trace the bidirectional message flow: kernel queues via `sigd_enq*()`, daemon replies arrive through `sigd_send()`. `as_indicate` is the accept/listen path handoff.

## `sources/bpf-next/net/atm/signaling.h`
- Purpose: public signaling-daemon interface for the ATM subtree.
- Important symbols: extern `sigd`, `sigd_enq2()`, `sigd_enq()`, `sigd_attach()`.
- Dependencies: ATM/ATMSVC core types.
- Integration role: lets `svc.c`, `ioctl.c`, and others interact with the signaling layer without pulling implementation details.
- Risks: API is thin and stateful; most invariants live in `signaling.c`.
- Study notes: `sigd_enq()` is the common convenience wrapper; `sigd_enq2()` is used when custom QoS/reply/session payload is needed.

## `sources/bpf-next/net/atm/svc.c`
- Purpose: ATM SVC socket family (`PF_ATMSVC`) built around userspace signaling coordination and common VCC transport.
- Important symbols: `svc_bind()`, `svc_connect()`, `svc_listen()`, `svc_accept()`, `svc_release()`, `svc_change_qos()`; `svc_proto_ops` wires SVC-specific socket operations; `svc_ioctl()` adds addparty/dropparty support.
- Dependencies: heavily depends on `signaling.c` (`sigd_enq*`, `sigd` state), `common.c` VCC transport helpers, and address/QoS flags in `atm_vcc`.
- Integration role: implements full connection-oriented ATM SVC semantics on top of the signaling daemon plus underlying VCC allocation.
- Risks: many sleep/wait loops depend on `ATM_VF_WAITING`, `ATM_VF_REGIS`, `ATM_VF_RELEASED`, `ATM_VF_CLOSE`, and daemon availability; abort path in `svc_connect()` is complex; accept queue uses SKBs carrying signaling messages.
- Study notes: main state machine is userspace-signal first, then `vcc_connect()` for data path. Compare with `pvc.c` to isolate what signaling adds.

## `sources/bpf-next/net/batman-adv/Kconfig`
- Purpose: build-time configuration surface for the batman-adv mesh subsystem and optional features.
- Important symbols/config: `BATMAN_ADV` main tristate; `BATMAN_ADV_BATMAN_V`, `BATMAN_ADV_BLA`, `BATMAN_ADV_DAT`, `BATMAN_ADV_MCAST`, `BATMAN_ADV_DEBUG`, `BATMAN_ADV_TRACING`.
- Dependencies: feature toggles constrain build composition and depend on kernel subsystems like `INET`, `CFG80211`, `EVENT_TRACING`, `BRIDGE`.
- Integration role: governs which source files in `Makefile` are compiled and what runtime capabilities exist.
- Risks: mixed built-in/module dependency exclusions (`CFG80211=m && BATMAN_ADV=y`, `BRIDGE=m && BATMAN_ADV=y`) matter for legal link combinations; BATMAN_V is explicitly experimental.
- Study notes: use this with `Makefile` to map feature flags to compilation units.

## `sources/bpf-next/net/batman-adv/Makefile`
- Purpose: build recipe for composing the batman-adv module from feature-dependent object files.
- Important symbols/config: `obj-$(CONFIG_BATMAN_ADV) += batman-adv.o`; conditional inclusion of BATMAN_V/BLA/DAT/MCAST/DEBUG/TRACING objects; `CFLAGS_trace.o := -I$(src)`.
- Dependencies: mirrors Kconfig symbols directly.
- Integration role: concrete linkage map for the subsystem.
- Risks: compile-time composition changes behavior materially; tracing/debug support is omitted unless enabled.
- Study notes: good file for identifying the subsystem’s major modules and optional slices before reading code.

## `sources/bpf-next/net/batman-adv/bat_algo.c`
- Purpose: algorithm registry/selection layer for batman-adv routing backends.
- Important symbols: global `batadv_routing_algo` default `"BATMAN_IV"`; `batadv_algo_list`; `batadv_algo_register()`, `batadv_algo_get()`, `batadv_algo_select()`; netlink dumper `batadv_algo_dump()`; module param validator `batadv_param_set_ra()`.
- Dependencies: relies on `struct batadv_algo_ops` from `main.h`, generic netlink family definitions, and registered algorithm implementations from other files.
- Integration role: decouples mesh core from specific routing metrics/protocol generations (IV vs V).
- Risks: registry is an unprotected hlist after init/registration assumptions; registration rejects partially implemented ops but only checks a subset.
- Study notes: this is the entry point for understanding how BATMAN_IV and BATMAN_V plug into the same mesh core.

## `sources/bpf-next/net/batman-adv/bat_algo.h`
- Purpose: declarations for the batman-adv routing algorithm registry.
- Important symbols: `batadv_routing_algo[]`, registry/select/dump APIs.
- Dependencies: includes `main.h` for core types and netlink types for dump callback.
- Integration role: shared contract between mesh core and algorithm implementations.
- Risks: none locally; semantics are implemented in `bat_algo.c`.
- Study notes: pairs with `bat_algo.c`; helpful for locating pluggable algorithm touchpoints.

## `sources/bpf-next/net/batman-adv/bat_iv_ogm.c`
- Purpose: BATMAN_IV implementation: OGM generation, aggregation, forwarding, duplicate protection, bidirectional-link metric calculation, originator/neighbor updates, and netlink dumps.
- Important symbols: `batadv_batman_iv` algorithm ops; interface lifecycle callbacks (`batadv_iv_ogm_iface_enable/disable/update_mac/primary_iface_set`); queueing/aggregation via `batadv_forw_packet`; receive path `batadv_iv_ogm_receive()` -> `batadv_iv_ogm_process()` -> per-outif processing; metric helpers like `batadv_iv_ogm_calc_tq()` and `batadv_iv_ogm_update_seqnos()`.
- Dependencies: broad integration with originator tables, neighbor ifinfo, routing updates, gateway selection, translation tables, TVLVs, hard-interface iteration, and management packet receive registration.
- Integration role: full legacy BATMAN_IV routing backend plugged into the generic algorithm registry and packet dispatch tables.
- Risks: very concurrency-heavy: RCU + spinlocks + mutexes + delayed work + refcounts; duplicate-window and bidirectional-link logic is stateful and easy to regress; aggregation correctness depends on timing, MTU, direct-link semantics, and queue ownership.
- Study notes: read in layers: interface setup/scheduling, send aggregation, receive validation, metric/originator updates, then dump/gateway helpers. `BATADV_IF_DEFAULT` marks internal-table processing distinct from per-egress forwarding.

## `sources/bpf-next/net/batman-adv/bat_iv_ogm.h`
- Purpose: minimal export for BATMAN_IV initialization.
- Important symbols: `batadv_iv_init()`.
- Dependencies: includes `main.h`.
- Integration role: lets the broader module initialize BATMAN_IV support without exposing internals.
- Risks: none locally.
- Study notes: intentionally tiny; implementation details are all in `bat_iv_ogm.c`.

## `sources/bpf-next/net/batman-adv/bat_v.c`
- Purpose: BATMAN_V top-level algorithm glue, combining ELP and OGMv2 submodules and defining BATMAN_V-specific algorithm ops, neighbor/originator/gateway dumps, and GW selection heuristics.
- Important symbols: `batadv_batman_v` algorithm ops; interface callbacks (`batadv_v_iface_activate/enable/disable/update_mac`); hardif/mesh init helpers; gateway selection via throughput-based `batadv_v_gw_*`.
- Dependencies: delegates packet formats and timers to `bat_v_elp.c` and `bat_v_ogm.c`; uses generic algorithm registry, gateway client logic, originator/neighbor tables, and netlink family definitions.
- Integration role: the main BATMAN_V backend registered with `batadv_algo_register()`.
- Risks: throughput-based comparisons require consistent `bat_v` ifinfo state; dump helpers assume per-neighbor throughput availability; gateway eligibility logic depends on `sel_class` thresholds in units of 100 kbps.
- Study notes: treat this as orchestration and algorithm policy, not packet-engine detail. Packet TX/RX is in the ELP/OGM files.

## `sources/bpf-next/net/batman-adv/bat_v.h`
- Purpose: public BATMAN_V API with config-dependent stubs.
- Important symbols/config: real functions under `CONFIG_BATMAN_ADV_BATMAN_V`; no-op/zero-return inline fallbacks otherwise.
- Dependencies: `main.h`.
- Integration role: keeps callers simple regardless of whether BATMAN_V was compiled.
- Risks: compile-time feature absence silently degrades to stubs; callers must not assume BATMAN_V internals exist.
- Study notes: standard kernel pattern for optional feature exposure.

## `sources/bpf-next/net/batman-adv/bat_v_elp.c`
- Purpose: BATMAN_V Echo Location Protocol engine for neighbor liveness and throughput estimation.
- Important symbols: periodic worker `batadv_v_elp_periodic_work()`, throughput probe/update helpers, interface enable/disable/activate hooks, `batadv_v_elp_packet_recv()` RX path, and `struct batadv_v_metric_queue_entry` for deferred metric updates.
- Dependencies: uses cfg80211 station stats, ethtool link settings, RTNL, EWMA throughput state on hardif neighbors, and OGM-originator helpers from `bat_v_ogm.c`.
- Integration role: supplies per-link throughput estimates that BATMAN_V OGM routing consumes.
- Risks: mixed sleepable and RCU contexts force deferred work queues; throughput probing falls back to hardcoded defaults when drivers lack data; `rtnl_trylock()` failures intentionally skip updates, so metric freshness can vary.
- Study notes: key distinction from BATMAN_IV is metric source: active/passive throughput estimation instead of TQ windows. Wireless probing is explicit and tied to minstrel-like sampling assumptions.

## `sources/bpf-next/net/batman-adv/bat_v_elp.h`
- Purpose: declarations for BATMAN_V ELP interface and RX hooks.
- Important symbols: enable/disable/activate/primary-set functions and `batadv_v_elp_packet_recv()`.
- Dependencies: `main.h`, `struct sk_buff`.
- Integration role: boundary between BATMAN_V orchestration and ELP implementation.
- Risks: none locally.
- Study notes: pairs directly with `bat_v_elp.c`; only exposes lifecycle and RX entry points.

## `sources/bpf-next/net/batman-adv/bat_v_ogm.c`
- Purpose: BATMAN_V OGMv2 engine: originator creation, periodic self-OGM emission, per-interface aggregation queues, route metric update, forwarding, and packet receive handling.
- Important symbols: `batadv_v_ogm_orig_get()`, timer helpers, aggregation queue helpers (`batadv_v_ogm_queue_on_if()`, `batadv_v_ogm_aggr_send()`), periodic sender `batadv_v_ogm_send_meshif()`, RX path `batadv_v_ogm_packet_recv()` -> `batadv_v_ogm_process()`, metric/route logic `batadv_v_ogm_metric_update()` and `batadv_v_ogm_route_update()`.
- Dependencies: uses TVLV container append/process, translation-table commit, hard-interface suppression checks, neighbor/originator ifinfo, and throughput metrics from ELP-maintained state.
- Integration role: data-plane control engine for BATMAN_V routing announcements and forwarding.
- Risks: aggregation queue is per-interface and lock-protected; sequence-window protection and last-forwarded tracking must prevent loops/duplication; forwarding decisions combine link throughput, path throughput, hop penalties, and neighbor selection, so stale ifinfo can misroute.
- Study notes: compared with BATMAN_IV, BATMAN_V has simpler packet semantics but stronger dependence on ELP-derived throughput. Read send path, then metric update, then forwarding rules.
