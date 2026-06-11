# Research: sources/bpf-next/net/sched/sch_hhf.c

Source group: `group-004133-5ad1857e2094`
Grouped report: `Docs/researches/groups/group-004133-5ad1857e2094_research.md`

## `sources/bpf-next/net/sched/sch_hhf.c`
Purpose: implements `hhf`, a Heavy-Hitter Filter qdisc that classifies flows into heavy-hitter vs non-heavy-hitter buckets and serves them with weighted DRR.

- Main state is `struct hhf_sched_data`: two `wdrr_bucket`s, exact heavy-hitter flow table `hh_flows`, multi-stage filter arrays `hhf_arrays[]` with corresponding valid-bitmaps, DRR lists `new_buckets`/`old_buckets`, and configurable thresholds/timeouts.
- Classification in `hhf_classify()` has two stages. First it probes the exact heavy-hitter table keyed by perturbed skb hash. If absent, it updates a four-array multi-stage filter and promotes the flow to heavy-hitter only if all estimated counters exceed `hhf_admit_bytes`.
- The implementation explicitly applies the paper’s optimizations: “shielding” by not updating counters for already-detected heavy hitters, and conservative update by only raising each counter to the minimum post-packet estimate.
- Enqueue appends to either HH or non-HH bucket, activating non-HH buckets on `new_buckets` with higher configured weight and HH buckets on `old_buckets` with weight 1. Dequeue is a DRR loop similar in style to `fq_codel` but with only two buckets.
- `hhf_change()` adjusts backlog limit, quantum, HH table limit, reset/admit/evict thresholds, and non-HH weight, while enforcing that `quantum * weight` stays in signed-int range.
- Risks: the heavy-hitter table is approximate and can false-positive by design. Periodic filter reset is based on jiffies and validity bitmaps rather than zeroing all counters, so interpreting transient stats requires understanding that lazy reset model. `seek_list()` also prunes expired entries opportunistically during lookups.
- Study notes: this file is a clean example of combining an approximate measurement algorithm with a very small scheduler core; the comments are unusually strong and worth trusting over inference.
