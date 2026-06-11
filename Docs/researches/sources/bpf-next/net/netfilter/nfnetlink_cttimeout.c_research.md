# Research: sources/bpf-next/net/netfilter/nfnetlink_cttimeout.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nfnetlink_cttimeout.c`
Userspace API for named conntrack timeout policies and default protocol timeout tuning. `struct ctnl_timeout` wraps `nf_ct_timeout` with name/refcount/RCU linkage; handlers parse protocol-specific nested timeout payloads via `l4proto->ctnl_timeout`, manage per-net lists, expose default get/set operations, and publish hooks through `nf_ct_timeout_hook`. Integration depends on conntrack L4 protocol descriptors, per-net timeout state, and netlink subsystem `NFNL_SUBSYS_CTNETLINK_TIMEOUT`; risks/study notes: replace only works for same L3/L4 kind, cleanup is split across `pre_exit`/`exit` with deferred untimeout, and unsupported protocols fail early with `-EOPNOTSUPP`.
