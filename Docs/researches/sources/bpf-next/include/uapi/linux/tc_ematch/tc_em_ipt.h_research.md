# Research: sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_ipt.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_ipt.h`
Purpose: tc ematch wrapper for iptables match modules. Important symbols: `TCA_EM_IPT_*` attr enum for hook, match name/revision, nfproto, and match data; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: netlink schema embedding xtables-style matches in tc classifiers. Risks/study: attr payload interpretation is delegated to named match modules.
