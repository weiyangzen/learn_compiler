# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/decap_sanity.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/decap_sanity.c`
Purpose: TC decapsulation sanity test checking checksum state transitions around `bpf_skb_adjust_room()` on matching IPv6/UDP packets. Important symbols are booleans `init_csum_partial`, `final_csum_none`, `broken_csum_start`, kernel-cast helper declaration, small helpers for skb head/headroom/checksum offsets, and `decap_sanity()`; dependencies include direct `struct sk_buff` field access via `bpf_cast_to_kern_ctx`, making this test tightly coupled to kernel skb semantics and intended checksum behavior.
