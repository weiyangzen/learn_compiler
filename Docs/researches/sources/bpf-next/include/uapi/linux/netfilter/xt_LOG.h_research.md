# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_LOG.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_LOG.h`
Purpose: shared LOG target flags and payload. Important symbols: `XT_LOG_*` flag bits, `XT_LOG_MASK`, `struct xt_log_info`. Integration role: common log prefix/level/options ABI used by xt logging targets; risks/study notes: comments note coupling with `nf_log.h` flag values.
