# Research: sources/bpf-next/include/net/tc_act/tc_police.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_police.h`
Purpose: tc policer action state for byte-rate and packet-rate enforcement. Important symbols: `tcf_police_params`, token fields in `struct tcf_police`, legacy `tc_police_compat`, and helpers computing burst/rate/mtu/overhead from locked params. Dependencies/integration: depends on tc action core, `psched_ratecfg`, protected dereference via `police->tcf_lock`, and local token-bucket runtime state under `tcfp_lock`. Risks/study notes: burst calculations encode unit conversions from nanoseconds to bytes/packets; correctness depends on understanding runtime tokens vs immutable RCU params.
