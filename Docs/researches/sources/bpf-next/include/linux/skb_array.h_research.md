# Research: sources/bpf-next/include/linux/skb_array.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/skb_array.h`
- Purpose: type-safe fixed-size FIFO queue for `struct sk_buff *`, implemented as a wrapper around `ptr_ring`.
- Important symbols: `struct skb_array`; produce/consume variants for normal/IRQ/BH/any context; emptiness/fullness checks; length peek helpers that include VLAN tag length; init/resize/cleanup helpers.
- Dependencies/configuration: kernel-only header depending on `ptr_ring`, `skbuff`, and VLAN helpers; allocation-facing wrappers use `alloc_hooks(...)`.
- Integration role: networking code can use a bounded skb queue with ptr_ring’s concurrency/context variants while keeping skb-specific destruction semantics.
- Risks: “fast” underscored helpers (`__skb_array_full`, `__skb_array_empty`) have extra correctness constraints around resizing and loop barriers; resize/unconsume paths will free leftover skbs through `kfree_skb`.
- Study notes: `skb_array_peek_len*()` is not just `skb->len`; it adds `VLAN_HLEN` when a tag is present, which matters for queue budgeting.
