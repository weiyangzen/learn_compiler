# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_skbedit.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_skbedit.h`
Purpose: tc skb metadata editing action ABI. Important symbols: `SKBEDIT_F_*` flags, empty `struct tc_skbedit`, and attrs for priority, queue mapping, mark, packet type, mask, flags, and max queue mapping; depends on `<linux/pkt_cls.h>`. Integration role: userspace requests direct skb field mutation via netlink. Risks/study: flag/attr combinations determine validity; this is pure control-plane schema.
