# Research: sources/bpf-next/net/core/skbuff.c

Source group: `group-004052-0b381d9c67fc`
Grouped report: `Docs/researches/groups/group-004052-0b381d9c67fc_research.md`

## `sources/bpf-next/net/core/skbuff.c`
Purpose: core `struct sk_buff` implementation for allocation, cloning/copying, fragment/page ownership, checksum and data access helpers, queue/list operations, segmentation/GSO support, metadata/extensions, timestamp/error reporting, VLAN/MPLS header edits, and splice/scatter-gather conversion. This is a central memory-management and packet-shaping layer for the networking stack.

Important symbols/configuration:
- Allocation/cache path: `__alloc_skb()`, `__netdev_alloc_skb()`, `napi_alloc_skb()`, `build_skb()`, `napi_build_skb()`, `slab_build_skb()`, per-CPU `napi_alloc_cache`, `netdev_alloc_cache`, slab caches initialized by `skb_init()`.
- Lifetime/free path: `skb_release_data()`, `skb_release_head_state()`, `__kfree_skb()`, `napi_consume_skb()`, `skb_attempt_defer_free()`, `kfree_skb_list_reason()`.
- Copy/clone/COW path: `skb_clone()`, `skb_copy()`, `__pskb_copy_fclone()`, `pskb_expand_head()`, `skb_realloc_headroom()`, `skb_expand_head()`, `skb_cow_data()`, `skb_try_coalesce()`.
- Data mutation/access: `skb_put()/push()/pull()/trim()`, `skb_copy_bits()`, `skb_store_bits()`, `skb_seq_read()`, `skb_find_text()`, `skb_splice_bits()`, `skb_to_sgvec()`.
- Fragment/page-pool support: `skb_pp_cow_data()`, `napi_pp_put_page()`, `skb_pp_frag_ref()`, `skb_append_pagefrags()`, `alloc_skb_with_frags()`, `skb_splice_from_iter()`, `__get_netmem()/__put_netmem()`.
- Checksum/GSO: `skb_checksum*`, `skb_copy_and_csum_bits()`, `skb_partial_csum_set()`, `skb_checksum_setup()`, `skb_segment()`, `skb_segment_list()`.
- Protocol/header transforms: `skb_vlan_untag()/pop()/push()`, `skb_eth_pop()/push()`, `skb_mpls_push()/pop()/update_lse()/dec_ttl()`.
- Optional compile-time branches shape behavior heavily: `CONFIG_SKB_EXTENSIONS`, `CONFIG_PAGE_POOL`, `CONFIG_TRACEPOINTS`, `CONFIG_NET_CLS_ACT`, `CONFIG_NET_CRC32C`, `CONFIG_INET`, `CONFIG_WIRELESS`, `CONFIG_XFRM`, `CONFIG_MPTCP`, `CONFIG_MCTP_FLOWS`, `CONFIG_CAN`, `CONFIG_INET_PSP`.

Dependencies and integration role:
- Depends on broad net/core and protocol infrastructure: `net_hotdata`, page frag/page_pool helpers, socket ownership/destructors, tracepoints, checksum helpers, splice/iov_iter/scatterlist, textsearch, GRO/GSO, VLAN/MPLS helpers, error queue/timestamp machinery, and BPF/XDP-visible paths (`skb_copy_bits()` comment explicitly notes BPF assembly ABI sensitivity).
- Integrates drivers/NAPI RX allocation, socket memory accounting, zerocopy send/recv, error queues, TX timestamp reporting, and segmentation before device transmission.
- Exports many helpers for other subsystems/modules via `EXPORT_SYMBOL*`, so layout/behavior is ABI-like inside the kernel.

Risks:
- Heavy concurrency/refcount sensitivity: cloned skb datarefs, fclone fast paths, per-CPU caches, RCU-managed drop reason registry, remote deferred free, error queue ownership.
- Geometry invariants are strict and panic on violation (`skb_over_panic`, `skb_under_panic`, many `BUG_ON/WARN_ON_ONCE` sites). Header offsets and `skb_shared_info` placement must stay coherent after head expansion/carve/pull operations.
- Fragment/page-pool handling mixes normal pages, `netmem`, page-pool refs, zerocopy refs, and managed fragment refs; bugs here can leak pages or double-drop refs.
- Several helpers recurse across `frag_list`/frags (`skb_copy_bits`, `__skb_to_sgvec`, segmentation, carve/trim paths); correctness depends on bounded geometry and fragment readability.
- Memory-accounting behavior changes with pfmemalloc, socket ownership, and destructor choice; wrong truesize or charge handling can distort socket memory pressure.

Study notes:
- Read in clusters: allocation/build, release/free, copy/clone/COW, data traversal, checksum, segmentation, protocol header mutation.
- Track the core invariants around `head/data/tail/end`, `len/data_len/truesize`, `skb_shinfo()`, and `users/dataref`.
- The NAPI fast path and page-frag/page-pool reuse are key performance paths; the slow paths are largely correctness/repair paths for shared/nonlinear buffers.
- `skb_copy_bits()`, `pskb_expand_head()`, `__pskb_pull_tail()`, and `skb_segment()` are especially high-value study targets because many higher-level helpers funnel through them.
