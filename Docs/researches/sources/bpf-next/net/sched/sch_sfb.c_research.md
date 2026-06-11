# Research: sources/bpf-next/net/sched/sch_sfb.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_sfb.c`
- Purpose: implements `sfb`, a Stochastic Fair Blue AQM that hashes flows into bins, tracks per-bin queue pressure/mark probability, and penalizes unresponsive flows.
- Important symbols/config: `struct sfb_sched_data`, `struct sfb_bucket`, `struct sfb_bins`, `struct sfb_skb_cb`; constants `SFB_LEVELS=8`, `SFB_NUMBUCKETS=16`; parameters like `rehash_interval`, `warmup_time`, `bin_size`, `increment`, `decrement`, `penalty_rate`, `penalty_burst`.
- Core flow: enqueue hashes the packet into active bins, updates per-bin `qlen`/`p_mark`, computes `p_min`, then either drops/marks early, rate-limits penalized flows, or enqueues into the child qdisc while saving hashes in skb CB for later decrement on dequeue.
- Dependencies: siphash perturbation keys, skb hash or external tcf classifier, child qdisc, ECN, jiffies-based rehash/double-buffer timing.
- Integration role: qdisc id `"sfb"` is a one-child classful AQM wrapper with a root filter block; class-management hooks mostly return `-ENOSYS` because per-class administration is not implemented.
- Risks: bin accounting depends on the saved per-skb hashes surviving until dequeue; double-buffer rehashing changes the active hash space over time; only aggregate child-drop stats are available when the child rejects enqueue.
- Study notes: focus on the hash/bucket update path in `sfb_enqueue()` and the penalty path for `p_min == SFB_MAX_PROB`; that is where SFB differs most from RED/PIE.
