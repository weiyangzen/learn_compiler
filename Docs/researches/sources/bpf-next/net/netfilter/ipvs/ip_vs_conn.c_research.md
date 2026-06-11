# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_conn.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_conn.c`
- Purpose: implements the IPVS connection table, including hashing, lookup, resize, lifetime management, destination/app binding, procfs iteration, randomized dropping, and per-netns initialization.
- Important symbols: module param `conn_tab_bits`; table globals `ip_vs_conn_tab_size`, `ip_vs_conn_cachep`; hash/key helpers `ip_vs_conn_hashkey*`; mutation helpers `ip_vs_conn_hash`, `ip_vs_conn_unlink`, `ip_vs_conn_fill_cport`; lookup APIs `ip_vs_conn_{in,out}_get*`, `ip_vs_ct_in_get`; resize worker `conn_resize_work_handler`; lifecycle functions `ip_vs_conn_new`, `ip_vs_conn_expire`, `ip_vs_conn_flush`.
- Dependencies: IPVS resizable hash-table abstraction (`ip_vs_rht`), RCU and `hlist_bl` bucket locking, seqcount for safe rehash/resize under concurrent readers, protocol data/app binding, destination management, conntrack integration, procfs, and sysctl-controlled behaviors.
- Integration role: this is the central runtime state store for load-balanced flows and templates. New connections are allocated from a slab, bound to a destination and packet transmitter, optionally bound to an app helper, hashed into possibly double-indexed tables, then looked up on inbound/outbound packet paths.
- Risks: concurrency is the dominant complexity. Rehashing, resizing, and late client-port fill (`IP_VS_CONN_F_NO_CPORT`) all mix RCU, seqcount, bucket locks, and per-connection locks; mistakes here would cause missed lookups or use-after-free. One-packet, template, sync, and no-cport flags each alter lifetime and lookup semantics. Resize work intentionally maintains at most two visible tables and depends on grace periods.
- Study notes: inbound lookups use `hn0` and optionally retry with zero client port; outbound lookups interpret addresses differently depending on forwarding method; `ip_vs_conn_expire` can recursively collapse control/template chains; procfs iterators detect table-generation changes via `conn_tab_changes` to avoid walking stale bucket layouts.
