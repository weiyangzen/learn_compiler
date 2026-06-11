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

## `sources/bpf-next/net/core/skmsg.c`
Purpose: implements `sk_msg` and `sk_psock` support for BPF socket map/message redirection paths, including scatter-gather message allocation/cloning/trimming, ingress queuing, backlog processing, verdict/parser program integration, and redirect/pass/drop handling for SK_MSG/SK_SKB/TCP-BPF/TLS paths.

Important symbols/configuration:
- `sk_msg` buffer management: `sk_msg_alloc()`, `sk_msg_clone()`, `sk_msg_trim()`, `sk_msg_free*()`, `sk_msg_return*()`, `sk_msg_zerocopy_from_iter()`, `sk_msg_memcopy_from_iter()`.
- Ingress receive path: `__sk_msg_recvmsg()`, `sk_msg_recvmsg()`, `sk_msg_is_readable()`, `sk_psock_skb_ingress_enqueue()`, `sk_psock_skb_ingress()`, `sk_psock_skb_ingress_self()`.
- `sk_psock` lifecycle/workqueue: `sk_psock_init()`, `sk_psock_drop()`, `sk_psock_destroy()`, `sk_psock_backlog()`, `sk_psock_stop()`, `sk_psock_link_pop()`.
- Verdict/parser integration: `sk_psock_msg_verdict()`, `sk_psock_skb_redirect()`, `sk_psock_verdict_apply()`, `sk_psock_tls_strp_read()`, `sk_psock_verdict_recv()`.
- Optional parser path under `CONFIG_BPF_STREAM_PARSER`: `sk_psock_init_strp()`, `sk_psock_start_strp()`, `sk_psock_stop_strp()`, `sk_psock_strp_read()`, `sk_psock_strp_parse()`, `sk_psock_strp_data_ready()`.
- Non-parser verdict-only path: `sk_psock_start_verdict()`, `sk_psock_stop_verdict()`, `sk_psock_verdict_data_ready()`.

Dependencies and integration role:
- Depends on `linux/skmsg.h`, `linux/skbuff.h`, scatterlists, socket memory/page-frag helpers, TCP/TLS hooks, tracepoints, and BPF program execution (`bpf_prog_run_pin_on_cpu`).
- Bridges packet buffers (`skb`) and message SG state (`sk_msg`) for socket-map redirection and receive delivery.
- Hooks socket callbacks/proto operations: saves/restores protocol callbacks, replaces `sk_data_ready`/`sk_write_space`, schedules backlog work, and uses `read_skb`/`sendmsg` style transport interfaces.
- Integrates with TLS receive verdicts and TCP stream parser framing, including “self-ingress” cases where data is redirected back into the same socket context.

Risks:
- Ring-buffer SG indexing is subtle: `start/end/curr/copybreak` and iterator macros must stay consistent across trim/free/clone/recv operations.
- Memory accounting is split between socket write memory, receive memory, `sk_mem_charge/uncharge`, page refs, and skb ownership; the code distinguishes `msg->skb`-owned memory from page-owned `sk_msg` memory.
- Backlog/retry behavior depends on state bits and delayed work; `-EAGAIN` preserves partial `len/off` state and requeues redirect metadata.
- Redirect correctness depends on BPF verdict plus redirect target bookkeeping; missing redirect target is treated as program bug and hard-fails.
- Callback replacement and teardown are concurrency-sensitive: RCU lookup, `sk_callback_lock`, refcounted `sk_psock`, RCU work destruction, and socket lifetime synchronization.

Study notes:
- Separate the file into two layers: `sk_msg` SG memory primitives first, `sk_psock` orchestration second.
- The most important control flow is `skb` verdict -> `__SK_PASS/__SK_REDIRECT/__SK_DROP` -> either ingress queue, socket send, or drop/error.
- `sk_psock_backlog()` is the key deferred execution loop; `__sk_msg_recvmsg()` is the key consumer path.
- Parser-enabled and parser-disabled paths share the same verdict/redirection concepts but differ in how packet boundaries are produced.
