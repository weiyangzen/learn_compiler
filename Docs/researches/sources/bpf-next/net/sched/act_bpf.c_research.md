# Research: sources/bpf-next/net/sched/act_bpf.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/act_bpf.c`
- Purpose: tc action that executes either classic BPF bytecode or an eBPF program of type `BPF_PROG_TYPE_SCHED_ACT`.
- Important symbols: `struct tcf_bpf_cfg`; `tcf_bpf_act()` runs the program and maps return values to tc opcodes; `tcf_bpf_init_from_ops()` builds a cBPF program from inline ops; `tcf_bpf_init_from_efd()` acquires an eBPF program by FD; `tcf_bpf_dump()` reports either bytecode or eBPF ID/tag/name.
- Dependencies/configuration: BPF core APIs (`bpf_prog_create`, `bpf_prog_get_type`, `bpf_prog_run_data_pointers`), tc action framework, per-net registration via `tcf_register_action()`.
- Integration role: lets tc attach programmable packet logic as an action stage, with replace semantics and RCU-safe program swapping.
- Risks: exactly one of inline ops or eBPF FD must be supplied; ingress execution temporarily pushes MAC header before running the program; unknown BPF return values collapse to `TC_ACT_UNSPEC`; replacement waits for `synchronize_rcu()` before freeing old program state.
- Study notes: the execution contract is “BPF may override the configured default action,” not “BPF always fully decides the action.”
