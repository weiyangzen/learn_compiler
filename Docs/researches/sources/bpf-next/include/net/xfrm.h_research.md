# Research: sources/bpf-next/include/net/xfrm.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/xfrm.h`

- Purpose: the primary internal IPsec/XFRM header defining states, policies, modes, offload contracts, protocol registration, helper APIs, and many inline policy/address/refcount utilities.
- Important symbols/configuration: protocol IDs/macros (`XFRM_PROTO_*`, aligners, module aliases), major structs `xfrm_state`, `xfrm_policy`, `xfrm_dst`, `xfrm_dev_offload`, `sec_path`, registration interfaces (`xfrm_type`, `xfrm_type_offload`, `xfrm_mode_cbs`, manager callbacks, AF info/protocol handlers), and extensive inline helpers for address matching, refcounting, policy checks, offload, marks, and skb control blocks.
- Dependencies: almost every networking/IPsec subsystem: sockets, dst/routing, IPv4/IPv6, netlink, audit, GRO, device offload, optional XFRM/IPv6/sysctl/BTF/audit/offload/migrate configs.
- Integration role: this is the internal ABI and coordination layer for SAD/SPD management, packet transform application, route bundling, hardware offload, mode/type modularization, socket policy inheritance, and netlink/PF_KEY key-manager interaction.
- Risks/study notes: extremely config-sensitive with many inline stubs; struct layouts are externally consumed by mode/type/offload modules and BPF/BTF hooks; RCU/refcount/lifetime rules are pervasive; policy and state matching depend on subtle address/family/mode semantics; skb control-block reuse is dense and easy to misuse outside intended call paths.
