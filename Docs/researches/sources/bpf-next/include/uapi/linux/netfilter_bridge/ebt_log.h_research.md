# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_log.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_log.h`
Purpose: bridge log watcher payload. Important symbols: `EBT_LOG_*` mask bits, prefix size, `ebt_log_info`, watcher name macro. Integration role: logs bridge frames with optional higher-layer decode flags; risks/study notes: `EBT_LOG_NFLOG` is excluded from `EBT_LOG_MASK`, signalling special compatibility handling.
