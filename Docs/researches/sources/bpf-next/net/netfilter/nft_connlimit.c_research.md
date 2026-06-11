# Research: sources/bpf-next/net/netfilter/nft_connlimit.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_connlimit.c`
Purpose: implement stateful connection-count limiting both as an expression and as an nft object (`NFT_OBJECT_CONNLIMIT`). Core symbols are `nft_connlimit_do_eval()`, `nf_conncount_add_skb()`, `nf_conncount_gc_list()`, and shared init/destroy/dump helpers used by both object and expression forms. Dependencies/integration: requires conntrack netns refs (`nf_ct_netns_get/put`), conncount list allocation/cache cleanup, supports clone+GC for expression state replication. Risks/study notes: failure path drops packets on unexpected conncount errors, object update changes only limit/invert and not list state, and softlimit behavior depends on GC side effects after `-EEXIST`.
