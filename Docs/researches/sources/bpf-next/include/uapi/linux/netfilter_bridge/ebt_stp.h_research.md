# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_stp.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_stp.h`
Purpose: bridge STP match ABI. Important symbols: many field bitmasks, `ebt_stp_config_info`, `ebt_stp_info`. Integration role: matches spanning-tree BPDUs on type, root/sender IDs, timers, etc.; risks/study notes: large config struct packs many low/high ranges and MAC masks, so zero-initialization matters.
