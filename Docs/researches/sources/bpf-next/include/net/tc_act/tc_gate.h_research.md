# Research: sources/bpf-next/include/net/tc_act/tc_gate.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_gate.h`
Purpose: tc gate action state for time-aware scheduling / taprio-like gating. Important symbols: `action_gate_entry`, `tcfg_gate_entry`, `tcf_gate_params`, `tcf_gate`, status bits `GATE_ACT_GATE_OPEN`/`GATE_ACT_PENDING`, and accessors like `tcf_gate_prio()/basetime()/cycletime()/get_list()`. Dependencies/integration: uses tc action core, hrtimer, clock offsets, linked-list schedule entries, and RCU-protected parameter replacement. Risks/study notes: `tcf_gate_get_list()` allocates with `GFP_ATOMIC` and validates `num_entries` against list traversal, so schedule consistency and realtime allocation failure are central risks.
