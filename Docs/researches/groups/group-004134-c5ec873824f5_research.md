## `sources/bpf-next/net/sched/sch_htb.c`
- Purpose: implements the classful `htb` qdisc, a hierarchical token bucket scheduler with borrowing, DRR-style leaf service, event-driven token/mode transitions, and optional hardware offload.
- Important symbols/config: `struct htb_sched`, `struct htb_class`, `struct htb_level`, `enum htb_cmode`; module params `htb_hysteresis` and `htb_rate_est`; protocol/version guard via `HTB_VER` vs `TC_HTB_PROTOVER`.
- Core flow: `htb_classify()` picks a leaf or direct queue; `htb_enqueue()` sends packets to leaf qdiscs or `direct_queue`; `htb_dequeue()` runs pending events, then walks levels/priorities and calls `htb_dequeue_tree()`; token accounting happens in `htb_charge_class()`.
- Data structures/dependencies: heavy use of RB trees for wait queues and per-priority row/feed trees; class hash via `qdisc_class_hash`; filters via `tcf_proto`/`tcf_block`; timing via `qdisc_watchdog`, `ktime_get_ns()`, and workqueue fallback; offload via `ndo_setup_tc(..., TC_SETUP_QDISC_HTB, ...)`.
- Integration role: exported as qdisc id `"htb"` with full class ops (`change`, `delete`, `graft`, stats dump, filter binding); supports software-only trees and root-only offload mode with per-TX-queue direct qdiscs.
- Risks: complex invariants between `prio_activity`, `cmode`, feed/row membership, and `pq_node`; parent leaf-to-inner and inner-to-leaf transitions are delicate; offload and software paths diverge significantly; `too many events` path shows scheduler pressure can defer work.
- Study notes: start with `htb_change_class()` for object lifecycle, then trace `htb_activate_prios()`/`htb_deactivate_prios()`, then `htb_dequeue()` plus `htb_do_events()` to understand runtime scheduling.

## `sources/bpf-next/net/sched/sch_ingress.c`
- Purpose: implements the filter-only `ingress` and `clsact` qdiscs; these are attachment points for classifier/action chains, not packet queues.
- Important symbols/config: `struct ingress_sched_data`, `struct clsact_sched_data`, `mini_Qdisc_pair`, `tcf_block_ext_info`; valid parents are strictly `TC_H_INGRESS` and `TC_H_CLSACT`.
- Core flow: `ingress_init()` and `clsact_init()` create/fetch TCX miniq entries, initialize `mini_Qdisc_pair`, and bind ingress/egress `tcf_block`s with binder types `FLOW_BLOCK_BINDER_TYPE_CLSACT_*`; destroy paths reverse this and drop ingress/egress queue accounting.
- Dependencies: `tcf_block_get_ext()`/`put_ext()`, `net/tcx.h` (`tcx_entry_fetch_or_create`, `tcx_miniq_inc/dec`, `tcx_entry_update/free`), RTNL dereference helpers, and chain-head callback `clsact_chain_head_change()`.
- Integration role: qdisc ids `"ingress"` and `"clsact"` expose block getters/setters for ingress and egress control planes, so BPF/tc classifiers can hook before normal egress qdiscs.
- Risks: behavior depends on correct parent handle and TCX entry lifetime; there is no queueing fallback; class operations are mostly placeholders, so callers must treat these as block anchors rather than schedulers.
- Study notes: compare `ingress_*` and `clsact_*` side by side; the main distinction is one ingress-only block versus dual ingress/egress block state.

## `sources/bpf-next/net/sched/sch_mq.c`
- Purpose: implements `mq`, a classful multiqueue root qdisc that creates one child qdisc per TX queue and mostly delegates queueing to them.
- Important symbols/config: `mq_offload()`, `mq_init_common()`, `mq_attach()`, `mq_dump_common()`, `mq_select_queue()`, `mq_graft()`, exported helpers for reuse by other code.
- Core flow: `mq_init_common()` validates root + multiqueue device, allocates `priv->qdiscs`, and creates one child qdisc per hardware TX queue; `mq_attach()` grafts those qdiscs onto device queues and drops the temporary array.
- Dependencies: per-queue netdevice APIs (`netdev_get_tx_queue`, `dev_graft_qdisc`), `ndo_setup_tc(..., TC_SETUP_QDISC_MQ, ...)`, qdisc offload dump helper, and child qdisc stats locking.
- Integration role: qdisc id `"mq"` acts as the canonical root scheduler for multiqueue NICs; class IDs map directly to queue numbers, and class ops expose graft/leaf/stats per queue.
- Risks: ownership of `priv->qdiscs` changes after `attach`; stats dumping locks every child qdisc and aggregates mixed lockless/locked stats; only valid on multiqueue root devices.
- Study notes: `mq` is structurally simple; the main value is understanding the exported helpers reused by related multiqueue schedulers.

## `sources/bpf-next/net/sched/sch_mqprio.c`
- Purpose: implements `mqprio`, a classful multiqueue priority scheduler that maps priorities to traffic classes and queues, optionally offloaded to hardware.
- Important symbols/config: `struct mqprio_sched`, `mqprio_enable_offload()`, `mqprio_parse_opt()`, `mqprio_parse_nlattr()`, `mqprio_parse_tc_entries()`, `mqprio_dump()`.
- Core flow: `mqprio_init()` validates root/multiqueue constraints, parses `struct tc_mqprio_qopt` plus optional nested attrs, allocates one child qdisc per TX queue, then either programs hardware via `ndo_setup_tc(..., TC_SETUP_QDISC_MQPRIO, ...)` or sets software `num_tc`/queue maps.
- Important configuration: optional attrs `TCA_MQPRIO_MODE`, `TCA_MQPRIO_SHAPER`, per-TC min/max rates, and `TCA_MQPRIO_TC_ENTRY` frame-preemption flags; preemption requires `ethtool_dev_mm_supported(dev)`.
- Dependencies: shared helpers in `sch_mqprio_lib.*`, netdevice TC mapping APIs, ethtool MM capability query, and offload contract `struct tc_mqprio_qopt_offload`.
- Integration role: qdisc id `"mqprio"` exposes two logical class regions: queue-backed classes `1..num_tx_queues` and virtual traffic-class nodes starting at `TC_H_MIN_PRIORITY`.
- Risks: nested netlink attrs are accepted only in hardware mode; min/max rate attrs are valid only with `TC_MQPRIO_SHAPER_BW_RATE`; dump-class and dump-stats logic must distinguish per-queue versus per-TC virtual classes.
- Study notes: focus on the separation between queue topology and traffic-class topology; `mqprio_dump_class_stats()` is the clearest place to see both models.

## `sources/bpf-next/net/sched/sch_mqprio_lib.c`
- Purpose: shared validation and reconstruction helpers for mqprio-style qdiscs.
- Important symbols: `mqprio_validate_qopt()`, `mqprio_validate_queue_counts()`, `mqprio_qopt_reconstruct()`, `mqprio_fp_to_offload()`, internal `intervals_overlap()`.
- Dependencies: `struct net_device` queue topology (`real_num_tx_queues`, `tc_to_txq`, `prio_tc_map`) and `struct tc_mqprio_qopt_offload`.
- Integration role: centralizes queue-count validation, user-visible qopt reconstruction from live device state, and frame-preemption flag conversion to an offload bitmask.
- Risks: validation logic is sensitive to `real_num_tx_queues` rather than `num_tx_queues`; overlap allowance is caller-controlled; reconstruction only fills configured traffic classes.
- Study notes: this file is small but semantically important because `mqprio` policy correctness largely depends on these helpers.

## `sources/bpf-next/net/sched/sch_mqprio_lib.h`
- Purpose: header exposing the shared mqprio helper API.
- Important symbols: prototypes for `mqprio_validate_qopt()`, `mqprio_qopt_reconstruct()`, and `mqprio_fp_to_offload()`.
- Dependencies: forward declarations for `net_device`, `netlink_ext_ack`, `tc_mqprio_qopt`, and offload structs/constants from included kernel headers.
- Integration role: establishes the narrow interface used by `sch_mqprio.c` and any other qdisc sharing this library.
- Risks: minimal code here; main ABI concern is keeping helper signatures aligned with callers and tc offload structs.
- Study notes: read together with `sch_mqprio_lib.c`; the header itself carries no extra policy.

## `sources/bpf-next/net/sched/sch_multiq.c`
- Purpose: implements `multiq`, a multiqueue scheduler that maps packets to per-hardware-queue child qdiscs and dequeues round-robin across available queues.
- Important symbols/config: `struct multiq_sched_data`, `multiq_classify()`, `multiq_tune()`, `multiq_enqueue()/dequeue()/peek()`, `bands`, `max_bands`, `curband`.
- Core flow: classification uses `tcf_classify()` plus `skb_get_queue_mapping()`; enqueue forwards to the selected child qdisc; dequeue rotates `curband` and skips `netif_xmit_stopped()` queues to avoid head-of-line blocking.
- Dependencies: tcf filter/block APIs, per-TX-queue status via `netdev_get_tx_queue()` and `netif_xmit_stopped()`, per-band child qdiscs created with `pfifo_qdisc_ops`.
- Integration role: qdisc id `"multiq"` provides class IDs per band/queue and can be retuned to current `real_num_tx_queues`.
- Risks: queue mapping fallback goes to band 0 when out of range; `multiq_tune()` dynamically purges/replaces child qdiscs across lock boundaries; only the root qdisc owns a filter block.
- Study notes: compare with `prio`: `multiq` is hardware-queue-aware and round-robin on dequeue, whereas `prio` is strict-priority and logical-band oriented.

## `sources/bpf-next/net/sched/sch_netem.c`
- Purpose: implements `netem`, a network emulator qdisc supporting delay, jitter, loss, duplication, reordering, corruption, rate limiting, and slot-based transmission models.
- Important symbols/config: `struct netem_sched_data`, `struct disttable`, `struct netem_skb_cb`, loss models `CLG_RANDOM` / `CLG_4_STATES` / `CLG_GILB_ELL`, `slot_config`, `delay_dist`, `slot_dist`.
- Core flow: `netem_enqueue()` applies loss/ECN, duplication, corruption, and reordering decisions, computes send time using delay/rate models, and inserts packets into the internal time FIFO (`t_head`/`t_tail` plus `t_root` RB tree); `netem_dequeue()` releases ready packets, optionally through a child qdisc.
- Dependencies: qdisc watchdog, ECN helpers, GSO segmentation, `prandom`/`rnd_state`, RB trees, nested netlink parsing, and optional child qdisc layering via `q->qdisc`.
- Integration role: qdisc id `"netem"` is both a standalone emulator and a one-child classful wrapper for stacking with other qdiscs.
- Risks: the internal tfifo repurposes skb scratch storage, so enqueue/dequeue invariants are strict; duplication is explicitly blocked from mixing with other duplicating netems in the same tree; corruption of GSO packets segments and recursively re-enqueues, which complicates backlog accounting.
- Study notes: follow `netem_change()` carefully; most behavior comes from netlink-controlled state, and enqueue order matters for understanding emergent effects.

## `sources/bpf-next/net/sched/sch_pie.c`
- Purpose: implements the PIE AQM scheduler, adapting drop/mark probability to keep queueing delay near a target.
- Important symbols/config: `struct pie_sched_data`, `pie_drop_early()`, `pie_process_dequeue()`, `pie_calculate_probability()`, `adapt_timer`, `struct pie_params/vars/stats`.
- Core flow: enqueue drops or ECN-marks early based on current probability and backlog; dequeue updates delay/drain-rate estimates; a timer periodically recomputes `vars->prob` from target error and queue-delay trend.
- Dependencies: shared PIE primitives from `net/pie.h`, ECN marking, psched time conversion, timer APIs, qdisc head/tail queue helpers.
- Integration role: qdisc id `"pie"` is a self-contained AQM with stats export through `tc_pie_xstats`.
- Risks: algorithm has two distinct delay-estimation paths depending on `dq_rate_estimator`; burst allowance suppresses early drops temporarily; timer and dequeue both mutate shared controller state, so lock expectations matter.
- Study notes: read `pie_params_init()`/`pie_vars_init()` from `net/pie.h` next; this file mostly wires policy, controller update cadence, and stats.

## `sources/bpf-next/net/sched/sch_plug.c`
- Purpose: implements `plug`, a control-plane qdisc that buffers traffic until explicit netlink release commands.
- Important symbols/config: `struct plug_sched_data`, state fields `unplug_indefinite`, `throttled`, `pkts_current_epoch`, `pkts_last_epoch`, `pkts_to_release`, byte `limit`; actions `TCQ_PLUG_BUFFER`, `TCQ_PLUG_RELEASE_ONE`, `TCQ_PLUG_RELEASE_INDEFINITE`, `TCQ_PLUG_LIMIT`.
- Core flow: enqueue either appends packets or drops above the byte limit; dequeue returns nothing while throttled, otherwise releases either all traffic (`unplug_indefinite`) or the committed packet count.
- Dependencies: only core qdisc/netdevice APIs and `tc_plug_qopt`; no filters, class ops, or timing subsystem.
- Integration role: qdisc id `"plug"` is a simple gate used for explicit output commit/checkpointing workflows.
- Risks: epoch accounting is packet-based while limit is byte-based; incorrect command ordering can leave the queue blocked or release unintended buffered traffic; dequeue side effects depend on external `netif_schedule_queue()` calls from `change()`.
- Study notes: the comments describe the intended protocol; the implementation is correspondingly minimal and state-machine driven.

## `sources/bpf-next/net/sched/sch_prio.c`
- Purpose: implements `prio`, a classful strict-priority scheduler with configurable priority-to-band mapping and optional hardware offload.
- Important symbols/config: `struct prio_sched_data`, `prio_classify()`, `prio_tune()`, `prio_offload()`, `prio2band[]`, `bands`, per-band `queues[]`.
- Core flow: classification checks for direct class selection via `skb->priority`, otherwise runs tcf filters and falls back to `prio2band`; enqueue goes to the selected band; dequeue/peek always scan bands from highest to lowest priority.
- Dependencies: tcf filter/block APIs, per-band child qdiscs, netdevice offload hook `TC_SETUP_QDISC_PRIO`, and qdisc graft/offload helper.
- Integration role: qdisc id `"prio"` is the classic strict-priority classful scheduler; class IDs correspond to bands and can host child qdiscs.
- Risks: strict priority can starve lower bands by design; tuning allocates new child qdiscs before commit and purges removed ones afterward; filter results and `skb->priority` major/minor handling determine subtle fallback behavior.
- Study notes: compare `prio_classify()` with `multiq_classify()`; they share filter-first structure but differ in band selection semantics and dequeue fairness.

## `sources/bpf-next/net/sched/sch_qfq.c`
- Purpose: implements `qfq`, a classful Quick Fair Queueing Plus scheduler using virtual time, grouped aggregates, and DRR inside aggregates.
- Important symbols/config: `struct qfq_sched`, `struct qfq_group`, `struct qfq_aggregate`, `struct qfq_class`; state bitmaps `ER/IR/EB/IB`; constants like `QFQ_MAX_INDEX`, `QFQ_MAX_SLOTS`, `QFQ_MAX_AGG_CLASSES`.
- Core flow: classes are grouped into aggregates by `(weight, lmax)`; enqueue activates classes inside aggregates, aggregates get timestamps `S/F` and are slotted into groups; dequeue serves the in-service aggregate, updates virtual time `V`, and reschedules aggregates when their budget is exhausted.
- Dependencies: class hash, tcf filter/block APIs, per-class child qdiscs, rate estimators, heavy use of lists, hlists, and fixed-point arithmetic.
- Integration role: qdisc id `"qfq"` provides classful fair sharing with per-class leaf qdiscs and explicit weight/lmax configuration via `TCA_QFQ_WEIGHT` and `TCA_QFQ_LMAX`.
- Risks: correctness depends on tight timestamp, slot, and bitmap invariants; aggregate changes can reparent active classes; total weight is bounded by `QFQ_MAX_WSUM`; dynamic `lmax` growth on enqueue can trigger aggregate migration.
- Study notes: start with aggregate lifecycle helpers (`qfq_find_agg`, `qfq_update_agg`, `qfq_activate_agg`, `qfq_deactivate_agg`) before diving into the eligibility math.

## `sources/bpf-next/net/sched/sch_red.c`
- Purpose: implements `red`, a Random Early Detection AQM with ECN, adaptive mode, child queueing, qevents, and hardware offload support.
- Important symbols/config: `struct red_sched_data`, RED flags (`TC_RED_ECN`, `TC_RED_HARDDROP`, `TC_RED_NODROP`), `red_enqueue()`, `__red_change()`, `red_adaptative_timer()`, `q->qdisc` child, `qe_early_drop`, `qe_mark`.
- Core flow: `red_enqueue()` updates average queue length, decides `RED_DONT_MARK` / `RED_PROB_MARK` / `RED_HARD_MARK`, optionally ECN-marks or drops, then enqueues into the child qdisc; dequeue updates idling state when the child becomes empty.
- Dependencies: RED controller logic from `net/red.h`, ECN helpers, child FIFO creation, timer for adaptive tuning, tcf qevents, `ndo_setup_tc(..., TC_SETUP_QDISC_RED, ...)`.
- Integration role: qdisc id `"red"` is a one-child classful wrapper; the class interface mainly exposes that child.
- Risks: configuration is split between historical flag bits, validated bitfield attrs, and extra qevent block attrs; adaptive timer plus idle-period handling must stay synchronized with child backlog; offload must mirror software params and stats.
- Study notes: `__red_change()` is the main configuration hub; pairing it with `red_dump()` clarifies the netlink surface.

## `sources/bpf-next/net/sched/sch_sfb.c`
- Purpose: implements `sfb`, a Stochastic Fair Blue AQM that hashes flows into bins, tracks per-bin queue pressure/mark probability, and penalizes unresponsive flows.
- Important symbols/config: `struct sfb_sched_data`, `struct sfb_bucket`, `struct sfb_bins`, `struct sfb_skb_cb`; constants `SFB_LEVELS=8`, `SFB_NUMBUCKETS=16`; parameters like `rehash_interval`, `warmup_time`, `bin_size`, `increment`, `decrement`, `penalty_rate`, `penalty_burst`.
- Core flow: enqueue hashes the packet into active bins, updates per-bin `qlen`/`p_mark`, computes `p_min`, then either drops/marks early, rate-limits penalized flows, or enqueues into the child qdisc while saving hashes in skb CB for later decrement on dequeue.
- Dependencies: siphash perturbation keys, skb hash or external tcf classifier, child qdisc, ECN, jiffies-based rehash/double-buffer timing.
- Integration role: qdisc id `"sfb"` is a one-child classful AQM wrapper with a root filter block; class-management hooks mostly return `-ENOSYS` because per-class administration is not implemented.
- Risks: bin accounting depends on the saved per-skb hashes surviving until dequeue; double-buffer rehashing changes the active hash space over time; only aggregate child-drop stats are available when the child rejects enqueue.
- Study notes: focus on the hash/bucket update path in `sfb_enqueue()` and the penalty path for `p_min == SFB_MAX_PROB`; that is where SFB differs most from RED/PIE.
