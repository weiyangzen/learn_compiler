# Research: sources/bpf-next/net/netfilter/nf_nat_masquerade.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_masquerade.c`
- Purpose: implements masquerade NAT for IPv4/IPv6 and asynchronous conntrack cleanup when interface/address state changes.
- Important symbols: `nf_nat_masquerade_ipv4()`, `nf_nat_masquerade_ipv6()`, `nf_nat_masq_schedule()`, `device_cmp()`, `inet_cmp()`, notifier handlers, `nf_nat_masquerade_inet_register_notifiers()/unregister_notifiers()`.
- Key config/state: `masq_refcnt`, `masq_worker_count`, `MAX_MASQ_WORKER_COUNT=16`, work items that iterate conntrack and kill affected entries.
- Dependencies: address selection (`inet_select_addr`, `ipv6_dev_get_saddr`), conntrack iteration cleanup, netdevice/inetaddr/inet6addr notifiers, NAT core.
- Integration role: specialized NAT mode that binds source NAT to current egress interface addresses and cleans stale mappings when those addresses disappear.
- Risks: cleanup is best-effort and can be skipped when worker pressure/allocation fails; notifier refcounting must stay balanced; IPv6 notifier path runs from atomic context and therefore defers work.
- Study notes: distinguish data-plane address selection from control-plane cleanup scheduling.
