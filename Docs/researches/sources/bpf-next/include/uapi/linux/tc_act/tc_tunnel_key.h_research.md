# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_tunnel_key.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_tunnel_key.h`
Purpose: tc tunnel-key set/release action ABI. Important symbols: `TCA_TUNNEL_KEY_ACT_*`, `struct tc_tunnel_key`, top-level encapsulation attrs (IPv4/IPv6 src/dst, key id, dst port, TOS, TTL, no-frag), and nested option attr trees for Geneve/VXLAN/ERSPAN; depends on `<linux/pkt_cls.h>`. Integration role: netlink schema for populating tunnel metadata before encapsulation or clearing it after decap. Risks/study: nested attribute parsing is central, and endian expectations are called out in comments.
