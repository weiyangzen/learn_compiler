# Research: sources/bpf-next/net/ipv6/seg6.c

Source group: `group-004082-39670a9bd71d`
Grouped report: `Docs/researches/groups/group-004082-39670a9bd71d_research.md`

## `sources/bpf-next/net/ipv6/seg6.c`
- Purpose: core SRv6 support outside the iptunnel datapath: SRH validation/extraction, ICMP helper logic, per-net state, and generic-netlink control plane for tunnel source and optional HMAC keys.
- Important symbols/config: `seg6_validate_srh`, `seg6_get_srh`, `seg6_icmp_srh`; genl handlers `seg6_genl_sethmac`, `seg6_genl_dumphmac`, `seg6_genl_set_tunsrc`, `seg6_genl_get_tunsrc`; per-net setup via `seg6_net_init`. `CONFIG_IPV6_SEG6_HMAC` gates the HMAC commands and backing storage.
- Dependencies: generic netlink, `seg6_hmac.*`, `seg6_iptunnel.*`, `seg6_local.*`, IPv6 SRH definitions, and per-net `seg6_pernet_data`.
- Integration role: acts as the module-level coordinator. It validates SRHs for consumers, exposes namespace-scoped configuration to userspace, initializes per-net tunnel source/HMAC tables, and boots/shuts down SRv6 submodules.
- Risks: SRH validation is strict about `type`, `hdrlen`, `first_segment`, `segments_left`, and TLV trailing layout; malformed packets/configs are dropped early. The genl handlers replace per-net pointers under mutex+RCU, so lifetime rules matter.
- Study notes: this file is mostly control-plane scaffolding. For datapath behavior, pair it with `seg6_iptunnel.c`; for cryptographic enforcement, pair it with `seg6_hmac.c`.
