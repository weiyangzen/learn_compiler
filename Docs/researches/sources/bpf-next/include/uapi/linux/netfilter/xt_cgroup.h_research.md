# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_cgroup.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_cgroup.h`
Purpose: match payloads for cgroup/classid matching. Important symbols: three revision structs, `XT_CGROUP_PATH_MAX`, path/classid/invert flags, opaque `priv`. Integration role: matches traffic by cgroup v1 classid or path-based cgroup ancestry; risks/study notes: v1 uses `PATH_MAX` while v2 hard-caps to 512 for ABI stability.
