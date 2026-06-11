# Research: sources/bpf-next/net/netfilter/nf_nat_core.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_core.c`
- Purpose: NAT core state management: tuple selection, collision handling, null bindings, hook dispatch integration, netlink NAT setup parsing, and module initialization.
- Important symbols: `nf_nat_setup_info()`, `nf_nat_alloc_null_binding()`, `nf_nat_packet()`, `nf_nat_inet_fn()`, `nf_nat_register_fn()/unregister_fn()`, `get_unique_tuple()`, `nf_nat_l4proto_unique_tuple()`, `find_best_ips_proto()`, `nfnetlink_parse_nat_setup()`, `nf_nat_init()/cleanup()`.
- Key state/config: `nf_nat_bysource` hash for source mapping reuse, `nf_nat_locks`, per-net `nat_net` hook-user tracking, `nat_hook` exported via RCU, NAT tuple collision heuristics and limited destructive retry for late TCP SYN collisions.
- Dependencies: conntrack core/helpers/seqadj/zones, siphash/jhash, netlink attribute parsing, BPF NAT registration, XFRM decode hooks, hook-entry raw insertion from `nf_internals.h`.
- Integration role: the central NAT engine used by protocol modules, nftables/xtables targets, helper modules, OVS/TC consumers, and BPF.
- Risks: tuple uniqueness logic is performance- and race-sensitive; source-hash cleanup must stay paired with conntrack lifecycle; hook registration multiplexes per-hook custom NAT logic through raw hook-entry lists; several paths rely on conntrack being unconfirmed.
- Study notes: study in layers: tuple selection, conntrack mutation, runtime packet manipulation decision, then hook registration/plumbing. The tuple collision comments are especially important for understanding odd edge cases.
