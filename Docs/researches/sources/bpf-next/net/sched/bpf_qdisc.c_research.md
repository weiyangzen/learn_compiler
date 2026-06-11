# Research: sources/bpf-next/net/sched/bpf_qdisc.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/bpf_qdisc.c`
- Purpose: enables `struct_ops` BPF implementations of `Qdisc_ops`, including registration, verifier rules, per-qdisc private data, prologue/epilogue injection, and qdisc-specific kfunc exposure.
- Important symbols/deps: verifier hooks `bpf_qdisc_is_valid_access()`, `bpf_qdisc_btf_struct_access()`, `bpf_qdisc_gen_prologue()`, and `bpf_qdisc_gen_epilogue()` restrict context and member access and inject hidden init/reset/destroy helpers. Exposed kfuncs include `bpf_skb_get_hash()`, `bpf_kfree_skb()`, `bpf_qdisc_skb_drop()`, `bpf_qdisc_watchdog_schedule()`, and `bpf_qdisc_bstats_update()`, filtered by attached `Qdisc_ops` member via `bpf_qdisc_kfunc_filter()`.
- Risks/study notes: supported writable/readable object surface is intentionally tiny (`Qdisc.limit`, queue length, qstats, `sk_buff.tstamp`, qdisc cb private bytes), so verifier behavior is central to correctness. `bpf_qdisc_init_prologue()` only allows root or `mq` parents and initializes the embedded watchdog stored in `struct bpf_sched_data`. Study `init_member()` as the ABI bridge: it forces `priv_size`, injects `peek = qdisc_peek_dequeued`, and validates/copies the qdisc name before `register_qdisc()`.
