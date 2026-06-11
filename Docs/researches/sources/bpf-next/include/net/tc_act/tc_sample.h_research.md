# Research: sources/bpf-next/include/net/tc_act/tc_sample.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_sample.h`
Purpose: tc sampling action state for psample export. Important symbols: `struct tcf_sample`, `rate`, `truncate`, `trunc_size`, `psample_group`, `psample_group_num`, and simple accessors. Dependencies/integration: plugs into tc action core and `net/psample.h`; `psample_group` is RCU-managed. Risks/study notes: sampling semantics are simple here, but actual export path and group lifetime should be traced in implementation.
