## `sources/bpf-next/net/netfilter/nft_payload.c`
- Purpose: implements the nftables `payload` expression for reading packet bytes and the setter variant for writing packet bytes, including inner-header extraction, VLAN header reconstruction, checksum updates, and limited hardware offload translation.
- Important symbols: `nft_payload_eval()`, `nft_payload_set_eval()`, `nft_payload_inner_eval()`, `nft_payload_inner_offset()`, `nft_payload_offload_*()`, `nft_payload_select_ops()`, `nft_payload_type`; config/state is carried in `struct nft_payload` and `struct nft_payload_set`.
- Dependencies/integration: tightly coupled to `sk_buff`, nft register parsing/dumping, netlink attrs `NFTA_PAYLOAD_*`, flow dissector offload keys, L4 helpers for TCP/UDP/GRE/IPIP, and checksum helpers for INET/SCTP; `select_ops` chooses fast-path ops for aligned small loads.
- Risks: many paths fail by setting `NFT_BREAK`, so malformed header state or fragmentation silently aborts rule evaluation; inner offset logic only supports a small tunnel/protocol set; VLAN emulation is split across copy/set paths and is easy to misread; checksum handling depends on `skb->ip_summed` state and protocol-specific constraints.
- Study notes: the file really contains three behaviors in one module: read payload, write payload, and offload lowering. The fast/normal ops are identical except for selection, so the optimization is in expression classification rather than separate eval logic.

## `sources/bpf-next/net/netfilter/nft_queue.c`
- Purpose: implements the nftables `queue` verdict expression, either to a fixed NFQUEUE number/range or to a queue number loaded from a register.
- Important symbols: `struct nft_queue`, `nft_queue_eval()`, `nft_queue_sreg_eval()`, `nft_queue_validate()`, `nft_queue_select_ops()`, `nft_queue_type`; flags include bypass and CPU fanout handling.
- Dependencies/integration: depends on nf_tables verdict registers, NFQUEUE encoding macros, `nfqueue_hash()`, `raw_smp_processor_id()`, and hook/family validation. `select_ops` chooses fixed-number or register-based form.
- Risks: register-based mode explicitly rejects `NFT_QUEUE_FLAG_CPU_FANOUT`; supported families exclude `NFPROTO_NETDEV` because `okfn` is missing; queue range overflow is guarded, but misconfiguration still resolves to immediate rule failure at init time.
- Study notes: fixed mode supports hash or CPU fanout across a queue range; register mode is much simpler and only wraps the loaded queue into `NF_QUEUE_NR()`.

## `sources/bpf-next/net/netfilter/nft_quota.c`
- Purpose: provides the stateful nftables `quota` expression and the quota object type, tracking consumed bytes and breaking evaluation once the threshold is crossed, optionally inverted.
- Important symbols: `struct nft_quota`, `nft_overquota()`, `nft_quota_do_eval()`, object callbacks `nft_quota_obj_*`, expression callbacks `nft_quota_*`, `nft_quota_clone()`.
- Dependencies/integration: uses `atomic64_t` for quota/consumed state, netlink attrs `NFTA_QUOTA_*`, object notification via `nft_obj_notify()`, and dual registration as both `NFT_OBJECT_QUOTA` and expression `"quota"`.
- Risks: consumed bytes are incremented for every seen packet regardless of invert mode; `flags` carries both user-visible invert state and an internal depleted bit; cloning creates a fresh `consumed` allocation, so expression instances do not share counters unless using the object form.
- Study notes: object mode adds one-shot depletion notification; dump/reset intentionally caps reported consumed bytes at the quota boundary even though internal counters may exceed it.

## `sources/bpf-next/net/netfilter/nft_range.c`
- Purpose: implements the nftables `range` expression, comparing a register value against inclusive lower/upper bounds and supporting EQ/NEQ semantics.
- Important symbols: `struct nft_range_expr`, `nft_range_eval()`, `nft_range_init()`, `nft_range_dump()`, `nft_range_type`.
- Dependencies/integration: depends on nft register load parsing, nested `NFTA_RANGE_FROM_DATA` / `TO_DATA`, and generic `nft_data_init()` / `nft_data_dump()` helpers.
- Risks: comparisons are raw `memcmp()` over packed register/data bytes, so behavior is bytewise rather than type-aware; only equal-length value payloads are accepted; unsupported op values fail init.
- Study notes: `NFT_RANGE_EQ` means “inside interval”, `NFT_RANGE_NEQ` means “outside interval”; there is no separate ordering normalization, so callers must provide `from <= to` in the intended byte order.

## `sources/bpf-next/net/netfilter/nft_redir.c`
- Purpose: implements the nftables `redir` NAT expression for IPv4, IPv6, and inet families, optionally redirecting to a protocol port range.
- Important symbols: `struct nft_redir`, `nft_redir_validate()`, `nft_redir_init()`, `nft_redir_eval()`, per-family expr types `nft_redir_{ipv4,ipv6,inet}_type`.
- Dependencies/integration: depends on NAT/conntrack namespace references (`nf_ct_netns_get/put`), redirect helpers `nf_nat_redirect_ipv4/ipv6()`, NAT hook validation, and `NFTA_REDIR_*` netlink attributes.
- Risks: `nft_redir_init()` sets `NF_NAT_RANGE_PROTO_SPECIFIED` when proto regs are present, then later overwrites `priv->flags` if `NFTA_REDIR_FLAGS` exists, which can drop that bit; only PREROUTING and LOCAL_OUT NAT hooks are allowed.
- Study notes: eval builds `struct nf_nat_range2` from registers at runtime, so port selection is data-driven. Family registration is split so module init/unwind has three separate code paths.

## `sources/bpf-next/net/netfilter/nft_reject.c`
- Purpose: shared reject support code used by family-specific reject modules; it parses/dumps reject configuration and maps nftables ICMPX codes to protocol-specific ICMP/ICMPv6 codes.
- Important symbols: exported `nft_reject_policy`, `nft_reject_validate()`, `nft_reject_init()`, `nft_reject_dump()`, `nft_reject_icmp_code()`, `nft_reject_icmpv6_code()`.
- Dependencies/integration: exports GPL symbols consumed by other reject modules and uses `NFTA_REJECT_*` netlink attrs plus Linux ICMP/ICMPv6 constants.
- Risks: only three reject types are accepted; ICMPX code translation guards with `WARN_ON_ONCE` and falls back to a default unreachable code on bad input.
- Study notes: this file does not send packets itself; it is the shared parsing/translation layer for family-specific evaluators.

## `sources/bpf-next/net/netfilter/nft_reject_inet.c`
- Purpose: inet-family evaluator for `reject`, emitting IPv4 or IPv6 unreachable/TCP reset replies based on the actual packet family and then dropping the packet.
- Important symbols: `nft_reject_inet_eval()`, `nft_reject_inet_validate()`, `nft_reject_inet_type`.
- Dependencies/integration: reuses shared reject init/dump/policy from `nft_reject.c` and calls IPv4/IPv6 reject helpers such as `nf_send_unreach()`, `nf_send_reset()`, `nf_send_unreach6()`, `nf_send_reset6()`.
- Risks: behavior depends on `nft_pf(pkt)` at runtime, so inet chains may still branch into family-specific paths; unsupported cases just fall through to `NF_DROP`.
- Study notes: this variant allows `NF_INET_INGRESS` in validation, unlike the generic helper’s narrower hook set.

## `sources/bpf-next/net/netfilter/nft_reject_netdev.c`
- Purpose: netdev-family reject implementation that synthesizes L2-framed IPv4/IPv6 reject packets on ingress and then drops the original packet.
- Important symbols: `nft_reject_queue_xmit()`, per-protocol send helpers, `nft_reject_netdev_eval()`, `nft_reject_netdev_validate()`, `nft_reject_netdev_type`.
- Dependencies/integration: uses Ethernet header access, `dev_hard_header()`, `dev_queue_xmit()`, netdev ingress hook validation, and IPv4/IPv6 reject skb constructors from nf_reject helpers.
- Risks: only works sensibly for Ethernet packets; broadcast/multicast destinations are explicitly ignored; non-IP ethertypes are silently dropped because there is no reject encoding.
- Study notes: unlike inet reject, this path must rebuild the L2 header before transmission, so Ethernet source/destination handling is part of the logic.

## `sources/bpf-next/net/netfilter/nft_rt.c`
- Purpose: implements the `rt` expression that reads routing metadata such as nexthop, TCP MSS, classid, or XFRM presence into nft registers.
- Important symbols: `struct nft_rt`, `get_tcpmss()`, `nft_rt_get_eval()`, `nft_rt_get_init()`, `nft_rt_validate()`, `nft_rt_type`.
- Dependencies/integration: depends on `skb_dst()`, IPv4/IPv6 route helpers, `nf_route()`, config-gated keys `CONFIG_IP_ROUTE_CLASSID` and `CONFIG_XFRM`, and netlink attrs `NFTA_RT_*`.
- Risks: evaluation breaks if `skb_dst()` is absent; supported key set changes with kernel config; `TCPMSS` is hook-restricted because it depends on meaningful routing/MTU context.
- Study notes: `get_tcpmss()` compares the current dst MTU with a reverse-route MTU estimate and returns `TCP_MSS_DEFAULT` on out-of-range results, so the value is defensive rather than a raw header field.

## `sources/bpf-next/net/netfilter/nft_set_bitmap.c`
- Purpose: bitmap-backed nftables set implementation optimized for tiny key spaces, using two generation bits per logical element plus a linked list of real elements.
- Important symbols: `struct nft_bitmap`, `struct nft_bitmap_elem`, `nft_bitmap_lookup()`, `insert/remove/activate/deactivate/flush`, `nft_bitmap_size()`, `nft_set_bitmap_type`.
- Dependencies/integration: depends on nft generation masks, set extension keys, commit mutex-aware RCU walks, and fixed key lengths of 1 or 2 bytes.
- Risks: `estimate()` rejects `klen > 2` and sets with element expressions; lookup returns a static dummy `nft_set_ext` instead of per-element metadata, so this backend is for membership tests rather than rich per-element datapath payloads.
- Study notes: the file’s long comment is important: `11`, `00`, `01`, `10` encode current/next generation state transitions, which explains why list state and bitmap bits must be updated together.

## `sources/bpf-next/net/netfilter/nft_set_hash.c`
- Purpose: contains two hash-backed set families: resizable `rhashtable` with timeout/eval/gc support, and simpler fixed-bucket hlist hashes including a 32-bit-key fast path.
- Important symbols: `struct nft_rhash`, `struct nft_rhash_elem`, `nft_rhash_lookup/update/gc/walk`, `struct nft_hash`, `nft_hash_lookup_fast()`, and exported set types `nft_set_rhash_type`, `nft_set_hash_type`, `nft_set_hash_fast_type`.
- Dependencies/integration: relies on `rhashtable`, nft dynset helpers, per-set GC transactions, generation masks, jhash, reciprocal bucket scaling, and optional expression GC callbacks.
- Risks: `nft_rhash_deactivate()` returns `&he->priv` even if lookup fails, which is a visible null-deref risk; the GC path is subtle and sequence-based to avoid racing ruleset updates; the plain hash backends do not support timeout/eval features.
- Study notes: `rhash` is the feature-rich backend for dynamic/time-based sets; `hash`/`hash_fast` are smaller and simpler, with `hash_fast` specializing `klen == 4` to a single-word jhash and direct key compare.

## `sources/bpf-next/net/netfilter/nft_set_pipapo.c`
- Purpose: implements the PIPAPO interval/set backend for concatenated ranged fields, using per-field lookup tables plus rule-mapping tables to classify arbitrary concatenations of ranges.
- Important symbols: `pipapo_refill()`, `pipapo_get_slow()/pipapo_get()`, `pipapo_insert()/expand()/map()/drop()`, clone/commit/abort paths, `nft_pipapo_lookup()`, `nft_pipapo_insert()`, `nft_set_pipapo_type`, optional `nft_set_pipapo_avx2_type`.
- Dependencies/integration: depends on structures from `nft_set_pipapo.h`, per-CPU scratch maps, local BH disabling, RCU-swapped `match` vs transaction `clone`, nft GC transactions, and optionally AVX2 lookup helpers.
- Risks: algorithmic complexity and memory growth are high; correctness depends on the unusual `match`/`clone` split and the datapath using genmask `0` until commit swaps pointers; many resize/overflow guards exist because rule expansion can explode for ranges.
- Study notes: three non-obvious behaviors matter most when reading this file: lookup is bitmap intersection across fields, insertion expands ranges into composing netmasks, and commit is copy-on-write rather than in-place mutation. Opportunistic GC happens during commit, not from a periodic worker.

## `sources/bpf-next/net/netfilter/nft_set_pipapo.h`
- Purpose: shared definitions for the PIPAPO backend, including sizing constants, layout/alignment rules, core structs, and inline helpers for bucket intersection and size estimation.
- Important symbols: `NFT_PIPAPO_*` constants, `union nft_pipapo_map_bucket`, `struct nft_pipapo_field`, `struct nft_pipapo_match`, `struct nft_pipapo`, `struct nft_pipapo_elem`, `pipapo_estimate_size()`, `pipapo_resmap_init()`.
- Dependencies/integration: ties the generic and AVX2 implementations together; field widths are bounded by `struct in6_addr`, concatenation count is tied to `NFT_REG32_COUNT`, and alignment hooks depend on `NFT_PIPAPO_ALIGN`.
- Risks: the include guard is incomplete in the visible file because `#define _NFT_SET_PIPAPO_H` is missing after `#ifndef`; that would make repeated inclusion unsafe unless compensated elsewhere.
- Study notes: `NFT_PIPAPO_RULE0_MAX` and the packed `to/n` mapping bucket layout explain many later overflow checks; the backend is deliberately specialized for concatenated interval sets, not generic single-field sets.

## `sources/bpf-next/net/netfilter/nft_set_pipapo_avx2.c`
- Purpose: x86-64 AVX2-accelerated lookup engine for PIPAPO, with specialized kernels for common field widths and a fallback to the generic bitmap logic for uncommon widths.
- Important symbols: AVX2 load/and/store macros, `nft_pipapo_avx2_refill()`, `nft_pipapo_avx2_lookup_*()` families, `pipapo_get_avx2()`, `nft_pipapo_avx2_lookup()`, `nft_pipapo_avx2_estimate()`.
- Dependencies/integration: requires `CONFIG_X86_64`, non-UML, AVX2 CPU support, usable kernel FPU context, and the shared PIPAPO field/match layout. It is selected by the AVX2 set type or at runtime by `pipapo_get()`.
- Risks: BH/FPU discipline is critical; the code mixes inline asm, per-CPU scratch state, and manual control-flow shortcuts, so maintenance burden is high; uncommon field sizes fall back to slower generic logic.
- Study notes: the acceleration is not a separate algorithm, just a vectorized implementation of the same bucket-intersection and refill pipeline. The file also optimizes result-map initialization by avoiding the generic all-ones fill for the first field.

## `sources/bpf-next/net/netfilter/nft_set_pipapo_avx2.h`
- Purpose: small interface layer for the AVX2 PIPAPO implementation, exposing alignment requirements and lookup/estimate entry points when AVX2 is available.
- Important symbols: `NFT_PIPAPO_ALIGN`, forward declaration of `struct nft_pipapo_match`, `nft_pipapo_avx2_estimate()`, `pipapo_get_avx2()`.
- Dependencies/integration: depends on x86 FPU/xstate headers and is included by both generic and AVX2 PIPAPO code.
- Risks: like `nft_set_pipapo.h`, the visible include guard lacks the matching `#define _NFT_SET_PIPAPO_AVX2_H`, so repeated inclusion protection is incomplete.
- Study notes: this header is intentionally tiny; almost all real logic lives in the `.c` file and the generic PIPAPO header.

## `sources/bpf-next/net/netfilter/nft_set_rbtree.c`
- Purpose: interval-capable rbtree set backend that keeps an ordered tree for updates and periodically rebuilds an RCU-published interval array for fast read-side binary search.
- Important symbols: `struct nft_rbtree`, `struct nft_array`, `nft_rbtree_lookup()/get()`, `__nft_rbtree_insert()`, `nft_rbtree_commit()/abort()`, `nft_rbtree_gc_scan()/queue()`, exported `nft_set_rbtree_type`.
- Dependencies/integration: depends on rbtree ordering, nft interval element conventions (`NFT_SET_ELEM_INTERVAL_END`), commit mutex and RW lock coordination, RCU-published `array`, and GC transaction helpers.
- Risks: interval overlap handling is intricate and uses `start_rbe_cookie` state across operations; anonymous sets use packed adjacency rules that differ from normal sets; update paths may fail on resize pressure before insertion/deactivation proceeds.
- Study notes: datapath lookup does not walk the tree at all once committed; it bsearches the compact `nft_array_interval` snapshot. The tree is kept in reverse order historically, which makes several traversal choices look inverted at first glance.

## `sources/bpf-next/net/netfilter/nft_socket.c`
- Purpose: implements the `socket` expression, exposing socket-derived properties such as transparent flag, mark, wildcard bind, and cgroup v2 ancestor id.
- Important symbols: `struct nft_socket`, `nft_socket_eval()`, `nft_socket_do_lookup()`, `nft_socket_wildcard()`, optional `nft_sock_get_eval_cgroupv2()`, `nft_socket_init()/dump()/validate()`, `nft_socket_type`.
- Dependencies/integration: depends on `skb->sk` or slow socket lookup helpers `nf_sk_lookup_slow_v4/v6`, register store parsing, inet/IPv6 socket state, and optional `CONFIG_SOCK_CGROUP_DATA`.
- Risks: only IPv4/IPv6/inet families and PREROUTING/LOCAL_IN/LOCAL_OUT hooks are supported; non-full sockets cannot serve mark/wildcard/cgroup data; cgroup level handling adds the user-requested level to the runtime subtree root level and can reject deep hierarchies.
- Study notes: eval prefers `skb->sk` if it belongs to the same net namespace, otherwise falls back to slow lookup and later drops the extra reference with `sock_gen_put()`. The cgroup key stores the user level separately from the effective absolute level for dump symmetry.
