# Research: sources/bpf-next/net/sched/sch_frag.c

Source group: `group-004133-5ad1857e2094`
Grouped report: `Docs/researches/groups/group-004133-5ad1857e2094_research.md`

## `sources/bpf-next/net/sched/sch_frag.c`
Purpose: provides fragmentation support for qdisc transmit hooks, reconstructing L2/qdisc metadata around IPv4/IPv6 fragmentation.

- `struct sch_frag_data` is per-CPU scratch storage holding saved dst, qdisc skb cb, VLAN metadata, original L2 header bytes, transmit callback, and a local bottom-half lock.
- `sch_frag_xmit_hook()` is the external entry point. If `tc_skb_cb(skb)->mru` is set and the skb exceeds MRU plus hard-header length, it calls `sch_fragment()`, otherwise it directly invokes the passed `xmit`.
- `sch_fragment()` supports IPv4 via `ip_do_fragment()` and IPv6 via `ip6_fragment()`. It installs a synthetic dst (`sch_frag_dst_ops`) with MTU callback, preserves/restores original metadata through `sch_frag_prepare_frag()` and `sch_frag_xmit()`, and drops unsupported protocols.
- `sch_frag_xmit()` rebuilds dst, qdisc control block, inner/VLAN metadata, and the MAC header for each emitted fragment before calling the original xmit function.
- Dependencies are low-level networking internals: skb dst ownership, `IPCB`/`IP6CB`, VLAN accel tags, and local per-CPU locking.
- Risks: only headers up to `VLAN_ETH_HLEN` are supported for saved L2 reconstruction; longer headers log and drop. Correctness depends on per-CPU critical sections around shared scratch storage. This code is easy to break if skb metadata layout assumptions change.
- Study notes: this is not a scheduler itself, but a binary/tooling-relevant helper used by qdisc transmit paths when MRU-based fragmentation is needed.
