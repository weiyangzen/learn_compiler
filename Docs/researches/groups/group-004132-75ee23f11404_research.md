## `sources/bpf-next/net/sched/sch_api.c`
- Purpose: core traffic-control/qdisc control plane for Linux `net/sched`; registers qdisc modules, creates/changes/grafts qdiscs and classes, manages shared rate/size tables, emits rtnetlink notifications, and wires RTM `{NEW,DEL,GET}{QDISC,TCLASS}` handlers.
- Important symbols: `register_qdisc()`/`unregister_qdisc()` maintain the global `qdisc_base` list under `qdisc_mod_lock`; `qdisc_create()`, `qdisc_change()`, `qdisc_graft()` implement lifecycle and parent-child attachment; `qdisc_lookup*()` and `qdisc_hash_add/del()` resolve handles; `qdisc_get_rtab()/put_rtab()` and `qdisc_get_stab()/put_stab()` deduplicate shaping metadata; `qdisc_watchdog_*()` wraps hrtimer-based wakeups; `qdisc_class_hash_*()` supports classful qdisc class lookup.
- Netlink/config surface: `rtm_tca_policy[]` defines accepted attrs such as `TCA_KIND`, `TCA_RATE`, `TCA_STAB`, ingress/egress block indices, and dump-invisible flag. The file validates many ABI-visible error cases through `extack` strings, so user-visible semantics are largely defined here.
- Dependencies: relies on rtnetlink, `net_device`/queue APIs, classifier APIs (`pkt_cls.h`, `tcf_block`, class walkers), stats helpers (`gnet_stats_*`), module autoloading (`request_module`), BPF-aware module refcount helpers (`bpf_try_module_get`, `bpf_module_put`), and qdisc ops provided by individual schedulers.
- Integration role: every concrete qdisc in this group plugs into this API via `struct Qdisc_ops`; this file is the dispatcher between userland `tc`, kernel object graphs, and driver offload callbacks (`ndo_setup_tc`, `TC_SETUP_*`, `TC_QUERY_CAPS`).
- Risks: heavy locking/RCU interplay around qdisc lookup/graft/offload is easy to regress; handle/parent loop validation is subtle; changing notification or extack behavior affects userspace ABI; shared table refcounting is manual; root ingress graft path has special lifetime rules around filter requests and miniq pointers.
- Study notes: trace `tc_modify_qdisc()` -> `__tc_modify_qdisc()` -> `qdisc_create()`/`qdisc_graft()` for qdisc lifecycle, and `tc_ctl_tclass()` -> `__tc_ctl_tclass()` for class lifecycle. Also note built-in qdisc registration in `pktsched_init()` and how `psched` proc/net exposure is per-netns.

## `sources/bpf-next/net/sched/sch_blackhole.c`
- Purpose: minimal qdisc that drops every packet immediately.
- Important symbols: `blackhole_enqueue()` calls `qdisc_drop()` and returns `NET_XMIT_SUCCESS | __NET_XMIT_BYPASS`; `blackhole_dequeue()`/`peek` always return `NULL`; `blackhole_qdisc_ops` exposes id `"blackhole"`.
- Dependencies: only basic qdisc API from `pkt_sched.h`; no private state, no class ops, no config parsing, no stats dumping beyond generic qdisc accounting.
- Integration role: simple plugin registered by `blackhole_init()` via `device_initcall`; usable anywhere `sch_api.c` can instantiate a qdisc by kind.
- Risks: essentially none in local logic, but return code semantics matter because callers may treat it as successful bypass rather than congestion/drop.
- Study notes: useful as a baseline example of the smallest possible `Qdisc_ops` implementation.

## `sources/bpf-next/net/sched/sch_cake.c`
- Purpose: CAKE is a full-featured integrated shaper/AQM/FQ scheduler combining bandwidth shaping, Diffserv tins, flow isolation, COBALT AQM, host isolation, optional ACK filtering, NAT-aware hashing, and multi-queue shared-rate mode (`cake_mq`).
- Important symbols/config: core state is `cake_sched_data`, with per-tin state in `cake_tin_data` and per-flow state in `cake_flow`; `cake_enqueue()` classifies, optionally splits GSO, applies ACK filtering, tracks buffer usage, and enforces buffer limit via `cake_drop()`; `cake_dequeue()` performs tin selection, DRR-like per-flow service, COBALT decisions via `cobalt_should_drop()`, and shaping via `cake_advance_shaper()`. Config enters through `cake_policy[]`, `cake_config_change()`, `cake_reconfigure()`, and Diffserv setup helpers like `cake_config_diffserv{3,4,8}()`.
- Dependencies: uses qdisc core/watchdog/stats, classifier block support (`tcf_block_get`, `tcf_classify`), flow dissector and optional conntrack NAT rewriting, GSO segmentation, ECN helpers, mq helpers (`mq_*`) for `cake_mq`, and many tc ABI enums/attrs (`TCA_CAKE_*`).
- Integration role: classful qdisc with minimal class interface mainly to expose per-flow stats and external filter block access. `cake_mq` wraps multiple child CAKE qdiscs and shares one config structure across TX queues while periodically dividing available rate among active queues.
- Risks: largest complexity in this group. Sensitive areas include flow/hash collision handling, host bulk-flow counters, mixed atomic/WRITE_ONCE state updates, GSO splitting/backlog compensation, ACK filter correctness for TCP options/SACK/timestamps, and rate reconfiguration interactions in autorate or shared mq mode. Many user-visible stats and netlink attrs form ABI.
- Study notes: follow the packet path `cake_classify()` -> `cake_hash()` -> `cake_enqueue()` -> `cake_dequeue()`; separately study COBALT (`cobalt_*`) and the diffserv/rate configuration layer. `cake_mq_*` is a distinct wrapper, not just a flag on single-queue CAKE.

## `sources/bpf-next/net/sched/sch_cbs.c`
- Purpose: Credit Based Shaper for TSN traffic, implementing IEEE 802.1Q CBS either in software or via driver offload.
- Important symbols/config: `cbs_sched_data` stores credits, slopes, credit bounds, target child qdisc, and offload mode. `cbs_enqueue_soft()` and `cbs_dequeue_soft()` implement credit accrual/depletion timing; `cbs_enable_offload()`/`cbs_disable_offload()` hand configuration to `ndo_setup_tc(TC_SETUP_QDISC_CBS)`; `cbs_policy[]` accepts `TCA_CBS_PARMS` (`struct tc_cbs_qopt`).
- Dependencies: wraps a child FIFO qdisc created by `qdisc_create_dflt()`, uses watchdog timing, ethtool link settings to derive `port_rate`, and a netdevice notifier to refresh rate on `NETDEV_UP/CHANGE`.
- Integration role: classful wrapper with exactly one child class/qdisc. Parent backlog/stats are maintained separately from the child, and configuration can switch between software scheduling and hardware offload.
- Risks: software timing depends on link speed estimation and timestamp arithmetic; offload/software transitions must keep behavior coherent; notifier lookup uses global `cbs_list`; only one matching qdisc is updated on notifier scan because loop breaks on first match.
- Study notes: focus on credit math helpers (`timediff_to_credits`, `delay_from_credits`, `credits_from_len`) and how parent/child qdisc accounting is mirrored.

## `sources/bpf-next/net/sched/sch_choke.c`
- Purpose: CHOKe AQM, a RED-derived queue that randomly compares incoming packets against queued packets and penalizes matching aggressive flows without maintaining explicit per-flow state.
- Important symbols/config: `choke_sched_data` combines RED parameters/vars with a ring-table `tab[]` that can contain holes. `choke_enqueue()` updates RED average queue size, optionally compares against a random queued skb via `choke_match_random()`, and then applies RED mark/drop logic. `choke_change()` parses `TCA_CHOKE_PARMS`, `TCA_CHOKE_STAB`, `TCA_CHOKE_MAX_P`, resizes the table, and reinitializes RED.
- Dependencies: depends on RED helpers (`red_*`), flow dissector digests cached in `choke_skb_cb`, ECN marking, qdisc stats/backlog helpers, and kvmalloc-backed packet table management.
- Integration role: standalone qdisc with minimal/no class hierarchy, but supports classifier override semantics indirectly through packet flow-key extraction rather than `cl_ops`.
- Risks: random-queue sampling over a sparse table with holes is approximate; resizing can drop packets while compacting; flow match depends on dissector digest and protocol equality only; head/tail hole maintenance must stay consistent with `sch->q.qlen`.
- Study notes: understand the two independent control layers in enqueue: CHOKe flow-match drop first, then RED early/forced mark/drop decisions.

## `sources/bpf-next/net/sched/sch_codel.c`
- Purpose: plain CoDel qdisc implementation on top of generic `codel` helpers.
- Important symbols/config: `codel_sched_data` holds `codel_params`, `codel_vars`, `codel_stats`, plus `drop_overlimit`. `codel_qdisc_enqueue()` timestamps packets and tail-enqueues until `sch->limit`; `codel_qdisc_dequeue()` delegates to `codel_dequeue()` using local `drop_func()` and `dequeue_func()`. `codel_change()` parses `TCA_CODEL_{TARGET,LIMIT,INTERVAL,ECN,CE_THRESHOLD}` and trims the queue if the limit shrinks.
- Dependencies: `net/codel.h`, `codel_impl.h`, `codel_qdisc.h`, plus generic qdisc queue helpers and stats copy helpers.
- Integration role: compact wrapper that adapts generic CoDel logic to qdisc queue operations and rtnetlink ABI.
- Risks: behavior is mostly in shared CoDel library code, so wrapper correctness is in queue accounting and parameter scaling (`usec` to CoDel internal shifted time). `TCQ_F_CAN_BYPASS` toggles on limit, which affects fast path semantics.
- Study notes: compare this file against more complex CoDel-derived schedulers to see what logic lives in shared library code versus qdisc wrapper code.

## `sources/bpf-next/net/sched/sch_drr.c`
- Purpose: classful Deficit Round Robin scheduler that serves child class qdiscs fairly according to per-class quantum.
- Important symbols/config: `drr_class` stores per-class qdisc, deficit, quantum, stats, and rate estimator; `drr_sched` stores active class list, classifier block, and class hash. `drr_change_class()` creates/updates classes from `TCA_DRR_QUANTUM`; `drr_enqueue()` classifies and enqueues into child qdisc; `drr_dequeue()` runs the DRR loop over `active`.
- Dependencies: class hash helpers from `sch_api.c`, tc filter block/classifier APIs, child qdisc creation with default `pfifo`, estimator helpers, and generic qdisc stats/backlog functions.
- Integration role: fully classful qdisc with `change/delete/find/graft/leaf/walk/tcf_block` ops, so it is a representative consumer of the `sch_api.c` class-management layer.
- Risks: active-list membership must track child emptiness correctly; `drr_qlen_notify()` only removes from active list and assumes parent notifications are accurate; classification can return filter actions like stolen/shot; per-class deficit and estimator updates are partially lockless.
- Study notes: trace `drr_classify()` and the active-list lifecycle (`cl_is_active`, `drr_enqueue`, `drr_dequeue`, `drr_qlen_notify`) to understand how classful qdiscs cooperate with the generic API.

## `sources/bpf-next/net/sched/sch_dualpi2.c`
- Purpose: modern dual-queue AQM for L4S/Prague-style traffic, combining a classic queue and low-latency queue with PI2 probability control, optional step marking, starvation protection, ECN-based classification, and optional early drop or GSO splitting.
- Important symbols/config: `dualpi2_sched_data` holds both queues, PI2 parameters (`pi2_target`, `pi2_tupdate`, `pi2_prob`, `pi2_alpha`, `pi2_beta`), step-threshold state, coupling/ECT/classification settings, memory limit, and stats. `dualpi2_qdisc_enqueue()` classifies via `dualpi2_skb_classify()`, optionally segments GSO, and stores enqueue timestamps in `dualpi2_skb_cb`; `dualpi2_qdisc_dequeue()` chooses between classic/L4S via WRR-like credit protection, then applies `must_drop()` and step AQM; `dualpi2_timer()` periodically recomputes marking probability with `calculate_probability()`.
- Dependencies: qdisc core, hrtimer, ECN helpers, classifier blocks, packet timestamping via skb cb, and tc ABI attrs `TCA_DUALPI2_*`. The L queue is an internal child `pfifo_qdisc`.
- Integration role: classful mainly for external filter attachment (`tcf_block`) and walk support; runtime behavior is mostly in its own dual-queue scheduler rather than generic class hierarchy.
- Risks: new 2024 code with more novel ABI and behavior. Sensitive points are alpha/beta scaling and overflow bounds, dual accounting between parent queue and internal L queue, deferred-drop backlog fixes, overload behavior differences (`drop_overload`), and enqueue/dequeue asymmetry when L-queue packets are counted in both queues.
- Study notes: study three layers separately: classification (`ecn_mask`, skb priority, tc filters), PI2 controller update loop, and dequeue arbitration (`c_protection_credit` plus step AQM).

## `sources/bpf-next/net/sched/sch_etf.c`
- Purpose: Earliest TxTime First scheduler for time-based transmission, optionally using deadline mode or hardware offload.
- Important symbols/config: `etf_sched_data` stores an rb-tree of queued skbs sorted by `skb->tstamp`, per-queue offload/deadline/clock config, `delta`, last transmitted txtime, and watchdog. `validate_input_params()` currently accepts only non-dynamic `CLOCK_TAI` and non-negative `delta`; `etf_enqueue_timesortedlist()` validates socket/txtime state and inserts into `rb_root_cached`; `etf_dequeue_timesortedlist()` either releases packets in `[txtime - delta, txtime]`, rewrites txtime in deadline mode, or drops expired packets with socket error reporting.
- Dependencies: qdisc watchdog, rb-tree helpers, socket/txtime APIs (`SOCK_TXTIME`, `sk_clockid`, errqueue reporting), and hardware offload via `ndo_setup_tc(TC_SETUP_QDISC_ETF)`.
- Integration role: standalone time-ordered qdisc used on a single TX queue, with optional driver-assisted scheduling. The queue discipline enforces application/socket contract as much as queue ordering.
- Risks: strict validation means user-visible failures depend on socket metadata and clock matching; expired packets can trigger asynchronous socket error queue traffic; offload only toggles driver state and does not replace the rb-tree scheduling path in this file; comments mention multiple clockids but validation currently hard-requires `CLOCK_TAI`, so behavior is intentionally narrower than the switch statement suggests.
- Study notes: concentrate on the two contract boundaries: socket-facing validation/error reporting (`is_packet_valid`, `report_sock_error`) and queue timing (`reset_watchdog`, `etf_dequeue_timesortedlist`).
