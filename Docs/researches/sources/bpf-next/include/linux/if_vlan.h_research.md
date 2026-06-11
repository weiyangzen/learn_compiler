# Research: sources/bpf-next/include/linux/if_vlan.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_vlan.h`
- Purpose: main kernel VLAN helper header: VLAN wire layouts, skb tag helpers, device-private VLAN state, feature negotiation, and tag insertion/removal.
- Important symbols: `struct vlan_hdr`, `struct vlan_ethhdr`, tag masks (`VLAN_PRIO_MASK`, `VLAN_VID_MASK`), skb tag accessors, `struct vlan_pcpu_stats`, `struct vlan_dev_priv`, device lookup APIs, tag insertion helpers (`__vlan_insert_*`, `vlan_insert_*`), protocol extraction helpers, `vlan_remove_tag()`, `vlan_features_check()`, `compare_vlan_header()`.
- Dependencies/integration: deeply tied to `sk_buff`, `net_device`, notifiers, RCU, per-CPU stats, netpoll, and optional `CONFIG_VLAN_8021Q`.
- Risks: many helpers mutate skb headroom/layout and may free the skb on failure. Hardware-accelerated tags (`skb->vlan_tci`/`vlan_proto`) and in-payload tags are handled differently; mixing the two incorrectly is a common bug source.
- Study notes: separate mental models for three cases: payload VLAN tag, hw-accelerated tag, and nested VLAN tags. `vlan_get_protocol*()` and `vlan_features_check()` are especially important in fast paths.
