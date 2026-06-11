# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_CLUSTERIP.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_CLUSTERIP.h`
Purpose: target payload for old CLUSTERIP load-sharing target. Important symbols: hash-mode enum, node limits, `CLUSTERIP_FLAG_NEW`, `ipt_clusterip_tgt_info`. Integration role: configures multicast MAC/shared-IP clustering behavior; risks/study notes: embeds internal config pointer and fixed max local node array.
