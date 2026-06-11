# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_MARK.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_MARK.h`
Purpose: compatibility wrapper exposing `xt_mark.h` through legacy include name. Integration role: keeps older userspace sources building; risks/study notes: actual structs are in the included header.
