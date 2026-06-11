# Research: sources/bpf-next/include/linux/netfilter_netdev.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter_netdev.h`
- Purpose: ingress/egress netdevice hook execution helpers for netfilter.
- Key symbols: `nf_hook_ingress_active()`, `nf_hook_ingress()`, `nf_hook_egress_active()`, `nf_hook_egress()`, `nf_skip_egress()`, `nf_hook_netdev_init()`.
- Dependencies/integration: uses per-device hook heads and `nf_hook_slow()` with `nf_hook_state_init()`; gated by `CONFIG_NETFILTER_INGRESS/EGRESS`.
- Risks/study notes: return conventions are subtle (`-1` for ingress consumed/accepted handoff, `NULL` skb on egress consume/drop); RCU locking requirements are explicit.
