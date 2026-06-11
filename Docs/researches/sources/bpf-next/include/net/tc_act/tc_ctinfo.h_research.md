# Research: sources/bpf-next/include/net/tc_act/tc_ctinfo.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_ctinfo.h`
Purpose: tc action state for deriving DSCP/mark behavior from conntrack metadata. Important symbols: `struct tcf_ctinfo_params`, `dscpmask`, `dscpstatemask`, `cpmarkmask`, `zone`, `mode`, `dscpmaskshift`, plus counters in `struct tcf_ctinfo`. Dependencies/integration: embeds into tc action framework; mode bits `CTINFO_MODE_DSCP` and `CTINFO_MODE_CPMARK` control behavior. Risks/study notes: semantics are mostly encoded in masks/shifts, so pairing this header with the UAPI/parser code is necessary to understand field extraction and counter updates.
