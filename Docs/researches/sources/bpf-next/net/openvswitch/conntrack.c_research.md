# Research: sources/bpf-next/net/openvswitch/conntrack.c

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/openvswitch/conntrack.c`
Purpose: OVS conntrack action implementation, including lookup/commit, NAT, helper/timeout attachment, ct mark/label updates, key extraction/serialization, and optional per-zone connection limits via a separate generic-netlink family. Important symbols: `struct ovs_conntrack_info`, `ovs_ct_execute()`, `ovs_ct_lookup()/commit()/clear()`, parsers `parse_ct()`/`parse_nat()`, serializers `ovs_ct_action_to_attr()`/`ovs_ct_put_key()`, and the `dp_ct_limit_genl_family` command handlers under `CONFIG_NETFILTER_CONNCOUNT`. Dependencies/integration: wraps netfilter conntrack/NAT/helper APIs, updates OVS `sw_flow_key` CT fields, and is invoked from `actions.c` through `OVS_ACTION_ATTR_CT` and `OVS_ACTION_ATTR_CT_CLEAR`. Risks/study notes: behavior changes heavily by config (`NF_NAT`, connlabels, timeouts, conncount); CT lookup reuses cached `skb->_nfct` when possible but can recover lost state after upcalls; commit path intentionally applies mark/labels before confirmation so initial conntrack events carry OVS-programmed metadata.
