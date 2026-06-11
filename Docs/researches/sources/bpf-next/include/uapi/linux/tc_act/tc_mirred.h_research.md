# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_mirred.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_mirred.h`
Purpose: tc mirror/redirect action ABI. Important symbols: `TCA_*_REDIR/MIRROR` action codes, `struct tc_mirred` with `eaction` and `ifindex`, and attrs including optional `BLOCKID`; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: userspace requests packet clone/redirect to ingress/egress or block targets. Risks/study: action code interpretation is numeric and fixed; wrong `ifindex`/block selection changes forwarding behavior directly.
