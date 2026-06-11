# Research: sources/bpf-next/net/netfilter/nft_set_rbtree.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_set_rbtree.c`
- Purpose: interval-capable rbtree set backend that keeps an ordered tree for updates and periodically rebuilds an RCU-published interval array for fast read-side binary search.
- Important symbols: `struct nft_rbtree`, `struct nft_array`, `nft_rbtree_lookup()/get()`, `__nft_rbtree_insert()`, `nft_rbtree_commit()/abort()`, `nft_rbtree_gc_scan()/queue()`, exported `nft_set_rbtree_type`.
- Dependencies/integration: depends on rbtree ordering, nft interval element conventions (`NFT_SET_ELEM_INTERVAL_END`), commit mutex and RW lock coordination, RCU-published `array`, and GC transaction helpers.
- Risks: interval overlap handling is intricate and uses `start_rbe_cookie` state across operations; anonymous sets use packed adjacency rules that differ from normal sets; update paths may fail on resize pressure before insertion/deactivation proceeds.
- Study notes: datapath lookup does not walk the tree at all once committed; it bsearches the compact `nft_array_interval` snapshot. The tree is kept in reverse order historically, which makes several traversal choices look inverted at first glance.
