# Research: sources/bpf-next/net/ipv4/ip_fragment.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/ip_fragment.c`
- Purpose: IPv4-specific fragment reassembly built on `inet_fragment.c`, including queue keying, timeout behavior, overlap handling, sysctls, and per-net fragment directory setup.
- Important symbols: `struct ipq` extends `inet_frag_queue` with ECN state, largest DF fragment, ingress ifindex, peer RID tracking, and peer pointer; `ip_defrag()` is the public enqueue/reassemble entry; `ip_check_defrag()` is a lightweight “defrag if needed” helper for callers with generic skb input.
- Reassembly path: `ip_find()` hashes by `{saddr,daddr,user,vif,id,protocol}`; `ip_frag_queue()` validates offsets, trims payload, inserts into the generic queue, tracks `FIRST_IN`/`LAST_IN`/`meat`, and triggers `ip_frag_reasm()` once complete.
- Timeout and policy: `ip_expire()` kills timed-out queues, optionally rebuilds routing for the first fragment, and conditionally emits `ICMP_EXC_FRAGTIME`; `frag_expire_skip_icmp()` suppresses ICMP in selected defrag users.
- Configuration and integration: per-net sysctls include `ipfrag_high_thresh`, `ipfrag_low_thresh`, `ipfrag_time`, and `ipfrag_max_dist`; integration depends on `inetpeer` for distance-based stale-queue detection and on `inet_frag` for storage/teardown.
- Risks and study notes: overlaps kill the whole queue, duplicates are dropped, and “too far” detection can reset a queue mid-stream; `max_df_size` feeds PMTU-aware re-fragmentation behavior by deciding when the reassembled skb should carry DF and `IPSKB_FRAG_PMTU`.
