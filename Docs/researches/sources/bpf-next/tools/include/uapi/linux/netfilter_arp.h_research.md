# Research: sources/bpf-next/tools/include/uapi/linux/netfilter_arp.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/netfilter_arp.h`
Purpose: ARP-specific Netfilter hook numbering on top of the base netfilter ABI. Important symbols are `NF_ARP`, `NF_ARP_IN`, `NF_ARP_OUT`, `NF_ARP_FORWARD`, and `NF_ARP_NUMHOOKS` for userspace builds; dependency is `linux/netfilter.h`. Integration role: this is a tiny specialization header for ARP hook indexing. Risks/study notes: it is intentionally narrow and inherits nearly all semantics from the generic netfilter header.
