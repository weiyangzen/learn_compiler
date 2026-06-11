# Research: sources/bpf-next/include/net/pie.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/pie.h`
- Purpose: definitions for the PIE AQM algorithm state, defaults, skb private metadata, and exported control functions.
- Important symbols: `struct pie_params`, `struct pie_vars`, `struct pie_stats`, `struct pie_skb_cb`; initializers `pie_params_init`, `pie_vars_init`; enqueue-time accessors; exported algorithm hooks `pie_drop_early`, `pie_process_dequeue`, `pie_calculate_probability`.
- Dependencies: qdisc timing/types via `pkt_sched.h`, ECN helpers, skbuff control buffer helpers.
- Integration role: used by the PIE qdisc implementation to maintain queue-delay-based probabilistic marking/dropping.
- Risks/study notes: skb CB use requires `qdisc_cb_private_validate`; defaults encode 15 ms target/update and 150 ms burst allowance; `avg_dq_rate` uses `WRITE_ONCE`, signaling concurrent readers.
