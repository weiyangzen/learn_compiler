# Research: sources/bpf-next/net/sched/sch_cake.c

Source group: `group-004132-75ee23f11404`
Grouped report: `Docs/researches/groups/group-004132-75ee23f11404_research.md`

## `sources/bpf-next/net/sched/sch_cake.c`
- Purpose: CAKE is a full-featured integrated shaper/AQM/FQ scheduler combining bandwidth shaping, Diffserv tins, flow isolation, COBALT AQM, host isolation, optional ACK filtering, NAT-aware hashing, and multi-queue shared-rate mode (`cake_mq`).
- Important symbols/config: core state is `cake_sched_data`, with per-tin state in `cake_tin_data` and per-flow state in `cake_flow`; `cake_enqueue()` classifies, optionally splits GSO, applies ACK filtering, tracks buffer usage, and enforces buffer limit via `cake_drop()`; `cake_dequeue()` performs tin selection, DRR-like per-flow service, COBALT decisions via `cobalt_should_drop()`, and shaping via `cake_advance_shaper()`. Config enters through `cake_policy[]`, `cake_config_change()`, `cake_reconfigure()`, and Diffserv setup helpers like `cake_config_diffserv{3,4,8}()`.
- Dependencies: uses qdisc core/watchdog/stats, classifier block support (`tcf_block_get`, `tcf_classify`), flow dissector and optional conntrack NAT rewriting, GSO segmentation, ECN helpers, mq helpers (`mq_*`) for `cake_mq`, and many tc ABI enums/attrs (`TCA_CAKE_*`).
- Integration role: classful qdisc with minimal class interface mainly to expose per-flow stats and external filter block access. `cake_mq` wraps multiple child CAKE qdiscs and shares one config structure across TX queues while periodically dividing available rate among active queues.
- Risks: largest complexity in this group. Sensitive areas include flow/hash collision handling, host bulk-flow counters, mixed atomic/WRITE_ONCE state updates, GSO splitting/backlog compensation, ACK filter correctness for TCP options/SACK/timestamps, and rate reconfiguration interactions in autorate or shared mq mode. Many user-visible stats and netlink attrs form ABI.
- Study notes: follow the packet path `cake_classify()` -> `cake_hash()` -> `cake_enqueue()` -> `cake_dequeue()`; separately study COBALT (`cobalt_*`) and the diffserv/rate configuration layer. `cake_mq_*` is a distinct wrapper, not just a flag on single-queue CAKE.
