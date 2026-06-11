## `sources/bpf-next/net/sched/sch_ets.c`
Purpose: implements the `ets` qdisc, a classful scheduler combining strict-priority bands and DRR-style bandwidth-sharing bands to match 802.1Qaz Enhanced Transmission Selection semantics.

- Key state is split between `struct ets_sched` and fixed-size `classes[TCQ_ETS_MAX_BANDS]`; `nstrict` partitions strict bands from deficit-based bands, `prio2band[]` maps skb priorities, and `active` holds currently backlogged DRR classes.
- Enqueue path is `ets_classify()` -> child `qdisc_enqueue()`. Classification first honors attached tc filters (`filter_list`/`block`), then falls back to `prio2band`. Dequeue first scans strict bands in order, then round-robins the `active` list using `quantum`/`deficit`.
- Netlink configuration is validated through `ets_policy`, `ets_qdisc_priomap_parse()`, and `ets_qdisc_quanta_parse()`. `ets_qdisc_change()` is the main reconfiguration path and also allocates default child `pfifo` qdiscs for newly added bands.
- Hardware integration is explicit: `ets_offload_change()`, `ets_offload_graft()`, `ets_offload_dump()`, and `ets_offload_destroy()` translate software state into `tc_ets_qopt_offload` for `ndo_setup_tc(TC_SETUP_QDISC_ETS, ...)`.
- Risks: band resizing is subtle because active-list membership, child qdisc lifetime, and offload state all change together; strict/non-strict transitions must preserve list invariants. `ets_class_qlen_notify()` relies on the parent qdisc’s `qlen` semantics and could be worth double-checking during offload or head-drop scenarios.
- Study notes: compare with `sch_prio` for strict-band behavior and `sch_drr` for deficit handling; the file is a good example of a “classful but not freely class-creatable” qdisc API.

## `sources/bpf-next/net/sched/sch_fifo.c`
Purpose: provides minimal FIFO qdiscs: packet-count-based `pfifo`, byte-count-based `bfifo`, and `pfifo_head_drop`.

- `pfifo_enqueue()` enforces `sch->limit` in packets; `bfifo_enqueue()` enforces it in bytes via `qdisc_pkt_len()`. `pfifo_tail_enqueue()` implements tail admission with head-drop replacement when full.
- `__fifo_init()` is shared init/change logic. If userspace provides no options, limits default from `tx_queue_len`, scaled by MTU for `bfifo`. It also sets `TCQ_F_CAN_BYPASS` when the configured limit is nonzero enough to allow direct transmission.
- Offload hooks are small but important: `fifo_offload_init()`, `fifo_offload_destroy()`, `fifo_offload_dump()` map to `TC_SETUP_QDISC_FIFO`.
- Exported helpers matter outside this file: `fifo_set_limit()` sends a synthetic change netlink attr to embedded FIFO-like qdiscs; `fifo_create_dflt()` creates a child qdisc and immediately applies a limit.
- Risks: `fifo_set_limit()` uses a string-prefix check on `ops->id + 1` to detect `*fifo`, which is intentionally hacky; callers must not assume it reconfigures arbitrary qdiscs. `pfifo_head_drop` skips offload init/destroy on purpose (`fifo_hd_init`, `fifo_hd_dump`).
- Study notes: this is foundational infrastructure, since other schedulers frequently create `pfifo_qdisc_ops` children by default.

## `sources/bpf-next/net/sched/sch_fq.c`
Purpose: implements `fq`, a per-flow fair queue with pacing support, delayed-flow scheduling, and limited priority banding.

- Core state is `struct fq_sched_data`: per-flow RB-tree hash table `fq_root`, `internal` fastpath flow, delayed-flow tree `delayed`, three `band_flows[]`, pacing knobs (`flow_max_rate`, `offload_horizon`, `low_rate_threshold`, `timer_slack`, `horizon`, `horizon_drop`), and many counters.
- `struct fq_flow` is central: each flow owns a FIFO-plus-rbtree packet queue, per-flow credit, band, pacing timestamp `time_next_packet`, and anchors into both the hash RB-tree and delayed RB-tree.
- `fq_classify()` prefers `skb->sk` identity, falls back to orphan hashing for listeners/TIME_WAIT/TCP_CLOSE, and can route to `internal` fastpath if `fq_fastpath_check()` decides the packet can bypass full fair-queue handling without breaking pacing/order constraints.
- Enqueue handles per-band limits, timestamp normalization, horizon capping/dropping, per-flow allocation/lookup, and flow activation into `new_flows`. Dequeue alternates across bands and per-band new/old RR lists, throttles paced flows into `delayed`, and updates ECN CE if packet lateness exceeds `ce_threshold`.
- Configuration is netlink-driven through `fq_policy` and `fq_change()`, including bucket count resizing via `fq_resize()`, compressed `prio2band` storage, configurable band weights, and pacing-related thresholds.
- Risks: ordering and pacing invariants are delicate. Fastpath eligibility depends on queue emptiness, delayed-flow horizon, and socket pacing state. Rehashing and GC must preserve `flows`/`inactive_flows` counts exactly. `fq_change()` drops backlog after config changes, so operator-visible behavior can change immediately.
- Study notes: this is one of the most sophisticated qdiscs in the subset; follow `fq_enqueue()`, `fq_dequeue()`, and `fq_change()` first, then study `fq_gc()`/`fq_resize()` for lifecycle behavior.

## `sources/bpf-next/net/sched/sch_fq_codel.c`
Purpose: implements `fq_codel`, combining stochastic flow hashing, DRR-style scheduling between flows, and CoDel AQM within each flow.

- Main state is `struct fq_codel_sched_data`: optional filter block, `flows[]`, `backlogs[]`, `flows_cnt`, DRR `quantum`, `memory_limit`, `drop_batch_size`, CoDel params/stats, and `new_flows`/`old_flows` lists.
- Classification uses `fq_codel_classify()`: explicit classid in `skb->priority`, tc filter result, or fallback hash. Each slot in `flows[]` is a stochastic flow bucket rather than exact per-flow tracking.
- Enqueue adds to a flow-local FIFO and per-flow backlog, activates empty flows onto `new_flows`, stores skb `truesize` in CoDel control block memory accounting, and enforces both packet limit and memory limit. Overflow handling uses `fq_codel_drop()`, which linearly scans for the fattest flow and drops up to `drop_batch_size` packets from it.
- Dequeue uses deficit-based selection between `new_flows` and `old_flows`, then delegates intra-flow dropping/marking to `codel_dequeue()` via `dequeue_func()` and `drop_func()`.
- Configuration is in `fq_codel_change()`: queue limits, target/interval, ECN, flow count, quantum, CE-threshold controls, batch size, and memory limit. Flow count is immutable once storage is allocated.
- Risks: overflow drop is intentionally O(number of flows), so stress behavior trades CPU for better fairness. `fq_codel_dump_class_stats()` walks per-flow skb chains under lock to compute queue length; it is inspection-only but not cheap. Memory and qlen trims in `change()` can drop buffered traffic immediately.
- Study notes: compare its DRR list handling with `sch_hhf.c`; this file is also a useful bridge between qdisc code and reusable CoDel helpers from `net/codel*.h`.

## `sources/bpf-next/net/sched/sch_fq_pie.c`
Purpose: implements `fq_pie`, combining stochastic per-flow queueing with PIE-based early-drop/ECN control per flow.

- Main structures are `struct fq_pie_flow` and `struct fq_pie_sched_data`; each flow tracks PIE variables, backlog, qlen, deficit, and FIFO chain, while qdisc-wide state keeps flow tables, new/old flow lists, PIE parameters, memory accounting, stats, and an adaptation timer.
- Classification mirrors `fq_codel`: direct classid, tc filter, else hash. Enqueue runs PIE admission via `pie_drop_early()`, with optional ECN marking when drop probability is below `ecn_prob`, then enqueues into the chosen flow and activates it on `new_flows`.
- Dequeue is DRR-based over `new_flows`/`old_flows`; each dequeued packet updates backlog, memory, per-flow state, and `pie_process_dequeue()`.
- `fq_pie_timer()` periodically walks flows in chunks of up to 2048 and updates their PIE probabilities under qdisc/root lock. The timer re-arms according to `tupdate` and uses `flows_cursor` to amortize work across rounds.
- Netlink configuration in `fq_pie_change()` covers packet limit, number of flows, target, update interval, alpha/beta, quantum, memory limit, ECN knobs, byte mode, and dequeue-rate estimator. Flow count cannot be changed after allocation.
- Risks: periodic timer work is stateful and only partial per invocation, so debugging transient behavior requires tracking `flows_cursor`. Memory-limit handling is advisory before enqueue and actual tail drop still happens via standard qlen trimming paths. `fq_pie_reset()` frees queued skbs but does not visibly zero backlog/qlen fields in each flow here, relying on reinit paths.
- Study notes: this file is the PIE counterpart to `fq_codel`; compare how each AQM integrates with the same round-robin flow scheduler idea.

## `sources/bpf-next/net/sched/sch_frag.c`
Purpose: provides fragmentation support for qdisc transmit hooks, reconstructing L2/qdisc metadata around IPv4/IPv6 fragmentation.

- `struct sch_frag_data` is per-CPU scratch storage holding saved dst, qdisc skb cb, VLAN metadata, original L2 header bytes, transmit callback, and a local bottom-half lock.
- `sch_frag_xmit_hook()` is the external entry point. If `tc_skb_cb(skb)->mru` is set and the skb exceeds MRU plus hard-header length, it calls `sch_fragment()`, otherwise it directly invokes the passed `xmit`.
- `sch_fragment()` supports IPv4 via `ip_do_fragment()` and IPv6 via `ip6_fragment()`. It installs a synthetic dst (`sch_frag_dst_ops`) with MTU callback, preserves/restores original metadata through `sch_frag_prepare_frag()` and `sch_frag_xmit()`, and drops unsupported protocols.
- `sch_frag_xmit()` rebuilds dst, qdisc control block, inner/VLAN metadata, and the MAC header for each emitted fragment before calling the original xmit function.
- Dependencies are low-level networking internals: skb dst ownership, `IPCB`/`IP6CB`, VLAN accel tags, and local per-CPU locking.
- Risks: only headers up to `VLAN_ETH_HLEN` are supported for saved L2 reconstruction; longer headers log and drop. Correctness depends on per-CPU critical sections around shared scratch storage. This code is easy to break if skb metadata layout assumptions change.
- Study notes: this is not a scheduler itself, but a binary/tooling-relevant helper used by qdisc transmit paths when MRU-based fragmentation is needed.

## `sources/bpf-next/net/sched/sch_generic.c`
Purpose: core qdisc infrastructure for allocation, lifecycle, dequeue/transmit orchestration, default qdisc attachment, watchdog handling, and shared helpers used by most schedulers.

- Important exported/global symbols include `default_qdisc_ops`, `noop_qdisc`, `pfifo_fast_ops`, `sch_default_prio2band`, `qdisc_alloc()`, `qdisc_create_dflt()`, `qdisc_reset()`, `qdisc_put()`, `dev_activate()`, `dev_deactivate()`, `psched_ratecfg_precompute()`, and mini-qdisc pair helpers.
- The dequeue/transmit engine centers on `dequeue_skb()`, `qdisc_restart()`, `__qdisc_run()`, and `sch_direct_xmit()`. It handles `gso_skb` requeues, bad-txq skbs, bulk dequeue, xmit validation, queue-frozen states, and requeue on `NETDEV_TX_BUSY`.
- Device integration code attaches default qdiscs, transitions active vs sleeping qdiscs, freezes/unfreezes TX queues, runs the watchdog, and manages lifecycle across interface up/down and queue-count changes.
- This file also defines built-in qdiscs: `noop`, `noqueue`, and `pfifo_fast`. `pfifo_fast` uses three `skb_array` rings keyed by `sch_default_prio2band`.
- Memory/lifecycle rules matter: qdisc objects carry refcounts, may have per-CPU stats allocations, are RCU-freed, and can be built-in vs dynamically destroyed. Many other files in this subset depend on `qdisc_create_dflt(&pfifo_qdisc_ops, ...)`, `qdisc_hash_add()`, `qdisc_watchdog_*`, and stats helpers defined here or nearby.
- Risks: concurrency is the main complexity. There are multiple locks/state bits (`qdisc_lock`, device TX lock, `__QDISC_STATE_*`, per-CPU/no-lock modes) and careful barriers. Bugs here affect every scheduler, especially around requeue, deactivate, and busy queue handling.
- Study notes: treat this as the substrate for the rest of the subset. Reading `qdisc_alloc/create/reset/put`, then `dequeue_skb` -> `sch_direct_xmit`, gives the most leverage.

## `sources/bpf-next/net/sched/sch_gred.c`
Purpose: implements `gred`, a Generic RED qdisc supporting multiple virtual queues (DPs), optional RIO/WRED behavior, and per-VQ or global RED/ECN flags.

- State is split between per-virtual-queue `struct gred_sched_data` and qdisc-wide `struct gred_sched`. `tab[MAX_DPs]` indexes VQs, `def` selects default DP, `flags` switch WRED/RIO modes, and `opt` stores hardware offload state.
- Enqueue maps `skb->tc_index` low bits to a DP via `tc_index_to_dp()`. If no matching VQ exists, packets can fall through to plain FIFO behavior when no default VQ is configured. Otherwise it computes RED average queue, optionally combines lower-priority qavgs in RIO mode, and decides between enqueue, ECN mark, or drop using `red_action()`.
- Dequeue is simple head dequeue plus per-VQ backlog/idling updates; the underlying queue storage is the parent qdisc queue, while RED state is maintained per VQ.
- Reconfiguration is split between `gred_change_table_def()` for qdisc-wide DP table properties and `gred_change_vq()`/`gred_change()` for individual VQ curves and flags. Validation for nested VQ attributes is extensive (`gred_vqs_validate()`).
- Offload support is substantial: `gred_offload(TC_GRED_REPLACE/DESTROY)` exports the full virtual-queue table, and `gred_offload_dump_stats()` merges hardware stats back into software-visible counters.
- Risks: mode interactions are subtle. WRED shares qavg/idleness across queues; RIO aggregates lower-priority qavg into higher-priority decisions. The same file also supports both global RED flags and per-VQ overrides, with explicit validation to prevent mixed inconsistent states. DP shadowing cleanup after `DPs` shrink is another place to watch.
- Study notes: this file is a good reference for a legacy but feature-rich netlink schema with nested virtual-queue metadata and offload round-tripping.

## `sources/bpf-next/net/sched/sch_hfsc.c`
Purpose: implements `hfsc`, a hierarchical classful scheduler using service curves for realtime, link-sharing, and upper-limit guarantees.

- The core model is `struct hfsc_class`, which embeds class hierarchy, child qdisc, filter block, statistics, RB-tree membership for eligible/deadline and virtual-time scheduling, and internal/runtime service curve state. `struct hfsc_sched` holds the root class, class hash, eligible tree, default class, and watchdog.
- Service-curve math is explicit and self-contained: `internal_sc`, `runtime_sc`, conversion helpers (`m2sm`, `m2ism`, `d2dx`, `sc2isc`), and runtime projection/update helpers (`rtsc_x2y`, `rtsc_y2x`, `rtsc_min`).
- Scheduling has two modes. Realtime uses `eligible` tree ordered by eligible time/deadline (`eltree_*`), while link-sharing walks per-parent `vt_tree`/`cf_tree` via virtual time and fit time (`vttree_*`, `cftree_*`). Enqueue activates classes with `init_ed()`/`init_vf()`, dequeue selects realtime if possible else link-sharing, then updates curve state with `update_ed()`/`update_vf()`.
- Class management is large: `hfsc_change_class()` creates or updates classes and service curves, allocates default child `pfifo` qdiscs, sets estimators, and forces parent upgrade from pure RT to fair-service capable mode when inner classes are introduced.
- Dependencies include generic class hash APIs, tc filter blocks, qdisc watchdogs, and heavy use of 64-bit arithmetic for service-curve timing.
- Risks: this is mathematically and structurally dense. Correctness depends on RB-tree membership invariants, curve updates on first enqueue vs post-dequeue, and level/period bookkeeping (`cl_vtperiod`, `cl_parentperiod`, `cl_cvtmin`, `cl_cvtoff`). Misconfiguration can also silently alter parent scheduling semantics via `hfsc_upgrade_rt()`.
- Study notes: read the service-curve helpers first, then class activation/update paths, then `hfsc_dequeue()`. It is the most algorithmically specialized scheduler in this subset.

## `sources/bpf-next/net/sched/sch_hhf.c`
Purpose: implements `hhf`, a Heavy-Hitter Filter qdisc that classifies flows into heavy-hitter vs non-heavy-hitter buckets and serves them with weighted DRR.

- Main state is `struct hhf_sched_data`: two `wdrr_bucket`s, exact heavy-hitter flow table `hh_flows`, multi-stage filter arrays `hhf_arrays[]` with corresponding valid-bitmaps, DRR lists `new_buckets`/`old_buckets`, and configurable thresholds/timeouts.
- Classification in `hhf_classify()` has two stages. First it probes the exact heavy-hitter table keyed by perturbed skb hash. If absent, it updates a four-array multi-stage filter and promotes the flow to heavy-hitter only if all estimated counters exceed `hhf_admit_bytes`.
- The implementation explicitly applies the paper’s optimizations: “shielding” by not updating counters for already-detected heavy hitters, and conservative update by only raising each counter to the minimum post-packet estimate.
- Enqueue appends to either HH or non-HH bucket, activating non-HH buckets on `new_buckets` with higher configured weight and HH buckets on `old_buckets` with weight 1. Dequeue is a DRR loop similar in style to `fq_codel` but with only two buckets.
- `hhf_change()` adjusts backlog limit, quantum, HH table limit, reset/admit/evict thresholds, and non-HH weight, while enforcing that `quantum * weight` stays in signed-int range.
- Risks: the heavy-hitter table is approximate and can false-positive by design. Periodic filter reset is based on jiffies and validity bitmaps rather than zeroing all counters, so interpreting transient stats requires understanding that lazy reset model. `seek_list()` also prunes expired entries opportunistically during lookups.
- Study notes: this file is a clean example of combining an approximate measurement algorithm with a very small scheduler core; the comments are unusually strong and worth trusting over inference.
