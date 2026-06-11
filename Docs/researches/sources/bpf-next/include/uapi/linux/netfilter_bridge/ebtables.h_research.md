# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebtables.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebtables.h`
Purpose: core ebtables rule/table ABI. Important symbols: verdict constants, `ebt_replace`, `ebt_entries`, `ebt_entry_match/watcher/target`, `ebt_entry`, socket option numbers, iteration macros; depends on bridge hook constants. Integration role: full bridge firewall table format with chained entry blocks and separate watcher stage; risks/study notes: the `bitmask==0`/`distinguisher` hack distinguishes chain headers from rules, and offset validation is critical.
