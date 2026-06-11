# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_CONNMARK.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_CONNMARK.h`
Purpose: compatibility wrapper exposing modern connmark header through old target filename. Important symbol: include of `xt_connmark.h`. Integration role: preserves source compatibility for code including `xt_CONNMARK.h`; risks/study notes: real ABI lives in the included header.
