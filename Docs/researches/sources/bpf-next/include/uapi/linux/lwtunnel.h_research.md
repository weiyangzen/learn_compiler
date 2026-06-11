# Research: sources/bpf-next/include/uapi/linux/lwtunnel.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/lwtunnel.h`
- Purpose: enumerates netlink attribute namespaces for lightweight tunnel encapsulation types and per-encap option families.
- Important symbols: `enum lwtunnel_encap_types`, `lwtunnel_ip_t`, `lwtunnel_ip6_t`, IP option sub-namespaces (Geneve/VXLAN/ERSPAN), BPF tunnel attrs, XFRM attrs, `LWT_BPF_MAX_HEADROOM`.
- Dependencies/configuration: standalone type/enum header used by rtnetlink-facing networking APIs.
- Integration role: userspace routing stacks encode nested netlink attributes for LWT encapsulation using these numeric IDs.
- Risks: this is only the ID catalog; correct payload shape must come from kernel docs/implementation. Adding new enums is ABI additive, so old userspace must probe/handle unknown attrs gracefully.
- Study notes: easiest mental model is “attr keyspace for lwtunnel rtnetlink messages,” grouped by encapsulation family.
