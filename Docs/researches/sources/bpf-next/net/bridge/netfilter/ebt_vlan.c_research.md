# Research: sources/bpf-next/net/bridge/netfilter/ebt_vlan.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_vlan.c`
Purpose: ebtables match for 802.1Q VLAN tag fields: VID, priority, and encapsulated protocol/length.

Important symbols/configuration: `ebt_vlan_mt()` supports both hw-accelerated VLAN tags and in-payload VLAN headers; `ebt_vlan_mt_check()` validates 802.1Q ethproto, bitmask/inversion, VID/prio ranges, and minimum encapsulated length constraints.

Dependencies and integration: xtables match `"vlan"`; uses `skb_vlan_tag_present()`, VLAN header parsing, and UAPI `ebt_vlan.h`.

Risks: semantics differ for VID 0 versus nonzero VID, and the checker silently clears `EBT_VLAN_PRIO` when a nonzero VID is requested because priority should then be ignored; hardware-tagged versus on-wire-tagged frames converge here, but only if skb metadata is correct.

Study notes: this file is a small bridge between skb offload metadata and legacy rule semantics.
