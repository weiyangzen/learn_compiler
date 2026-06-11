# Research: sources/bpf-next/net/netfilter/nf_conntrack_netlink.c

Source group: `group-004108-673b06336b20`
Grouped report: `Docs/researches/groups/group-004108-673b06336b20_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_netlink.c`
- Purpose: nfnetlink control plane for conntrack and expectation objects: dump/get/create/update/delete, statistics, event export, and optional glue hooks for other netfilter subsystems.
- Important symbols/config: dump/build helpers `ctnetlink_dump_*`, object builders `ctnetlink_fill_info` and `ctnetlink_exp_fill_info`, tuple/zone/filter parsers, mutators `ctnetlink_change_*`, creators `ctnetlink_create_conntrack` and `ctnetlink_create_expect`, event notifiers `ctnl_notifier`, subsystem descriptors `ctnl_subsys` and `ctnl_exp_subsys`, and optional glue hook `ctnetlink_glue_hook`.
- Dependencies: nearly every conntrack subsystem visible here: core, tuple/l4proto parsing, expectations, helpers, NAT, seqadj, accounting, timestamp, labels, synproxy, secmark/LSM, nfnetlink transport, per-net notifiers, and extensive RCU/spinlock/refcount coordination.
- Integration role: this is the user-kernel ABI surface for conntrack state. It serializes conntracks/expectations into netlink attributes, parses user requests back into tuples/options, emits async events, and exposes per-CPU/global stats.
- Risks: concurrency is the main complexity driver, with mixed RCU, bucket locks, expectation locks, refcounts, and resumable dump state (`last_id`); feature behavior is heavily config-gated and returns `-EOPNOTSUPP` in many branches; the unconfirmed dump path is currently a stub returning `0`, so that API surface is visibly incomplete in this snapshot.
- Study notes: best reading order is tuple dump/parse helpers -> filter parsing/matching -> `ctnetlink_{get,new,del}_conntrack` -> expectation CRUD -> event notification/init. `ct_nla_policy` and `exp_nla_policy` are the UAPI map for what userspace may send.
