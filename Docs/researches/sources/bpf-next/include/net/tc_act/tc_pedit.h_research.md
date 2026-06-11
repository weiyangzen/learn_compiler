# Research: sources/bpf-next/include/net/tc_act/tc_pedit.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_pedit.h`
Purpose: tc packet editor action state for masked field rewrites. Important symbols: `tcf_pedit_key_ex`, `tcf_pedit_parms`, RCU-held key arrays, and accessors `tcf_pedit_nkeys()/htype()/cmd()/mask()/val()/offset()`. Dependencies/integration: depends on tc action core and UAPI pedit definitions; supports optional extended keys (`tcfp_keys_ex`). Risks/study notes: getters assume index validity and may observe mixed generations if parameters change concurrently; `tcfp_off_max_hint` indicates implementation-side bounds optimizations worth following.
