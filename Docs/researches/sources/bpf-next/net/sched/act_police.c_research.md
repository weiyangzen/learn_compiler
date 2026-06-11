# Research: sources/bpf-next/net/sched/act_police.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_police.c`
- Purpose: token-bucket policer action supporting byte-rate, peak-rate, EWMA average-rate, and packet-per-second policing, with separate configured actions for conforming and exceeding traffic.
- Important symbols/deps: `tcf_police_init()` parses `TCA_POLICE_TBF` plus optional rate tables, 64-bit rates, packet-rate attrs, and fallback result; it precomputes `psched_ratecfg`/`psched_ppscfg` into `tcf_police_params`. `tcf_police_act()` combines estimator checks, MTU validation, and token accounting under `tcfp_lock`.
- Risks/study notes: byte-rate and packet-rate modes are mutually exclusive, and fallback `goto chain` is forbidden. The action path is subtle: `p->action` is the exceed/default action, while `p->tcfp_result` is returned on conform. Offload translation is rich but only for actions that map cleanly to `FLOW_ACTION_*`.
