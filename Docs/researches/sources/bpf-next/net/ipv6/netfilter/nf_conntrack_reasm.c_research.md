# Research: sources/bpf-next/net/ipv6/netfilter/nf_conntrack_reasm.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/nf_conntrack_reasm.c`
- Purpose: IPv6 fragment reassembly implementation used specifically by connection tracking / netfilter defragmentation, not generic local-delivery reassembly.
- Important symbols/config: global `inet_frags nf_frags`; per-net state `struct nft_ct_frag6_pernet`; exported entry point `nf_ct_frag6_gather()`. Sysctls expose timeout and high/low thresholds under `net/netfilter`.
- Integration role: `nf_ct_frag6_gather()` finds the fragment header, rejects truncated first fragments, locates/creates a queue with `fq_find()`, and feeds fragments into `nf_ct_frag6_queue()`. When complete, `nf_ct_frag6_reasm()` removes the fragment header, rebuilds payload metadata, updates ECN, and marks the skb fragmented in `IP6CB`.
- Dependencies: shared IPv6 fragment infrastructure (`inet_frags`, `frag_queue`, `ip6frag_*` helpers), net namespace registration, sysctl registration, skb checksum helpers.
- Risks/study notes: several failure modes intentionally map to drop or “queued” semantics (`-EINPROGRESS`, `-EPROTO`, `-EINVAL`). `find_prev_fhdr()` walks extension headers manually; malformed or truncated chains are a key study area. Reassembly mutates skb layout via `memmove`, so header offsets and checksum adjustments are critical correctness points.
