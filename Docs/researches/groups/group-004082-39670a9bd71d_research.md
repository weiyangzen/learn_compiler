## `sources/bpf-next/net/ipv6/route.c`
- Purpose: main IPv6 routing/FIB frontend for the kernel. It owns route lookup (`ip6_route_lookup`, `rt6_lookup`, `ip6_pol_route*`), dst creation/validation (`ip6_dst_alloc`, `ip6_dst_check`, `ip6_rt_copy_init`), cache/exception management, PMTU/redirect handling, route add/delete paths, rtnetlink/ioctl glue, per-net init, `/proc`, sysctls, and BPF iterator registration.
- Important symbols/config: `ip6_dst_ops_template`/`ip6_dst_blackhole_ops`, null/prohibit/blackhole route templates, `rt6_uncached_list`, exception buckets keyed by `siphash`, multipath selection via `fib6_select_path` and `rt6_multipath_hash`, and heavy feature gating with `CONFIG_IPV6_MULTIPLE_TABLES`, `CONFIG_IPV6_SUBTREES`, `CONFIG_IPV6_ROUTER_PREF`, `CONFIG_IPV6_ROUTE_INFO`, `CONFIG_PROC_FS`, `CONFIG_SYSCTL`, `CONFIG_BPF_SYSCALL`.
- Dependencies: deep coupling to core IPv6 and FIB subsystems (`ip6_fib`, `fib6_rules`, neighbour discovery, addrconf, lwtunnel, nexthop, xfrm, rtnetlink, l3mdev, dst cache/metrics, flow dissector, SNMP stats). This file is the integration point where device state, neighbour state, FIB entries, and userspace route APIs meet.
- Integration role: lookup paths resolve `fib6_info` to concrete `rt6_info`/`dst_entry`, maintain per-cpu or exception-cached routes, and feed packet ingress/egress (`ip6_route_input`, `ip6_route_output_flags`). Control-plane paths create/delete/update routes from RA, ioctl, rtnetlink, and sysctl-triggered GC. It also exports behaviors other IPv6 code depends on: PMTU updates, redirect processing, default router management, and nexthop validation.
- Risks: correctness depends on RCU/refcount discipline (`from`, per-cpu dsts, exception buckets), careful device teardown replacement with `blackhole_netdev`, and subtle cache invalidation via cookies/sernums. Multipath, subtree-aware exception lookup, and redirect/PMTU cloning all have branchy behavior that is easy to regress. Netlink parsing and deletion logic are feature-rich and sensitive to flag combinations (`RTF_CACHE`, `RTF_GATEWAY`, `RTNH_F_ONLINK`, `NLM_F_*`).
- Study notes: read in layers: `fib6_table_lookup`/`rt6_select` for base FIB choice, `fib6_select_path` for ECMP/nexthop resolution, `rt6_find_cached_rt` plus exception insert/remove for cloned routes, then control-plane entry points (`ip6_route_add`, `ip6_route_del`, `inet6_rtm_*`). The per-net init/cleanup block at the end shows what global state this file owns.

## `sources/bpf-next/net/ipv6/rpl.c`
- Purpose: pure RPL source-routing header compression/decompression helpers for IPv6 addresses.
- Important symbols/config: `ipv6_rpl_srh_decompress`, `ipv6_rpl_srh_compress`, `ipv6_rpl_srh_calc_cmpri`, `ipv6_rpl_srh_calc_cmpre`, plus small helpers for prefix-tail copy and segment-data positioning. Compression works by sharing a common prefix with `daddr` and storing only suffix bytes.
- Dependencies: `struct ipv6_rpl_sr_hdr` and IPv6 address layout from `<net/rpl.h>`/`<net/ipv6.h>`. No routing or skb logic here; this is buffer-format manipulation only.
- Integration role: supplies the format conversion primitives used by RPL tunnel code to move between expanded segment-address arrays and compressed wire representation.
- Risks: callers must provide a valid `n`, destination prefix basis, and enough backing memory for input/output headers; this file does no explicit bounds validation. Compression quality depends entirely on shared-prefix scans against `daddr`.
- Study notes: `cmpri` applies to the first `n` segments, `cmpre` to the last one. `hdrlen`/`pad` computation in `ipv6_rpl_srh_compress` is the key ABI-visible detail.

## `sources/bpf-next/net/ipv6/rpl_iptunnel.c`
- Purpose: lightweight tunnel (LWT) implementation for RPL SRH insertion on ingress/egress.
- Important symbols/config: `struct rpl_lwt` with `dst_cache`, `rpl_build_state`, `rpl_validate_srh`, `rpl_output`, `rpl_input`, and `rpl_do_srh_inline`. Netlink policy accepts only `RPL_IPTUNNEL_SRH`; built state sets both `LWTUNNEL_STATE_INPUT_REDIRECT` and `...OUTPUT_REDIRECT`.
- Dependencies: uses IPv6 routing (`ip6_route_output`, `ip6_route_input`), dst caching, lwtunnel registration, and the compression helpers from `rpl.c` (`ipv6_rpl_srh_compress`). Validation also depends on `ipv6_chk_rpl_srh_loop`.
- Integration role: attaches RPL encapsulation behavior to routes via lwtunnel ops, rewrites skb headers to inject a compressed RPL routing header, then resolves/caches the post-rewrite IPv6 route for forwarding.
- Risks: header rewriting is sensitive to `skb_cow_head`, checksum adjustment, and saved `lwtstate` pointers used to avoid dst reference loops. State validation is intentionally strict: nonzero `cmpri/cmpre`, multicast final segment, inconsistent `hdrlen`, or bad loop check reject the SRH.
- Study notes: output/input paths share the same pattern as other lwt encap modules: try cached dst, rewrite packet, route if needed, cache result unless it would self-reference. `rpl_do_srh_inline` is the core packet transform.

## `sources/bpf-next/net/ipv6/seg6.c`
- Purpose: core SRv6 support outside the iptunnel datapath: SRH validation/extraction, ICMP helper logic, per-net state, and generic-netlink control plane for tunnel source and optional HMAC keys.
- Important symbols/config: `seg6_validate_srh`, `seg6_get_srh`, `seg6_icmp_srh`; genl handlers `seg6_genl_sethmac`, `seg6_genl_dumphmac`, `seg6_genl_set_tunsrc`, `seg6_genl_get_tunsrc`; per-net setup via `seg6_net_init`. `CONFIG_IPV6_SEG6_HMAC` gates the HMAC commands and backing storage.
- Dependencies: generic netlink, `seg6_hmac.*`, `seg6_iptunnel.*`, `seg6_local.*`, IPv6 SRH definitions, and per-net `seg6_pernet_data`.
- Integration role: acts as the module-level coordinator. It validates SRHs for consumers, exposes namespace-scoped configuration to userspace, initializes per-net tunnel source/HMAC tables, and boots/shuts down SRv6 submodules.
- Risks: SRH validation is strict about `type`, `hdrlen`, `first_segment`, `segments_left`, and TLV trailing layout; malformed packets/configs are dropped early. The genl handlers replace per-net pointers under mutex+RCU, so lifetime rules matter.
- Study notes: this file is mostly control-plane scaffolding. For datapath behavior, pair it with `seg6_iptunnel.c`; for cryptographic enforcement, pair it with `seg6_hmac.c`.

## `sources/bpf-next/net/ipv6/seg6_hmac.c`
- Purpose: SRv6 HMAC key storage, lookup, compute, insertion, and skb validation.
- Important symbols/config: per-CPU `hmac_storage` ring buffer, `seg6_hmac_compute`, `seg6_hmac_validate_skb`, `seg6_hmac_info_lookup/add/del`, `seg6_push_hmac`, and per-net rhashtable init/teardown. Supported algorithms are `SEG6_HMAC_ALGO_SHA1` and `...SHA256`.
- Dependencies: crypto helpers (`hmac_sha1*`, `hmac_sha256*`), SRH/TLV layouts, per-net `seg6_pernet_data`, and device config `idev->cnf.seg6_require_hmac`.
- Integration role: provides the cryptographic backend used by SRv6 tunnel/header insertion and inbound SRH policy checks. The per-net hashtable is the state store manipulated by the genl layer in `seg6.c`.
- Risks: validation behavior depends on `seg6_require_hmac` policy (`mandatory`, `optional-if-present`, `disabled`). The HMAC text format is fixed and ABI-relevant: source address, `first_segment`, flags, key id, then all segments. The fixed ring buffer caps usable segment count (`plen >= SEG6_HMAC_RING_SIZE` returns `-EMSGSIZE`).
- Study notes: `seg6_get_tlv_hmac` assumes the HMAC TLV is the last 40 bytes of the SRH payload area. `seg6_hmac_compute` is the function to read carefully if verifying interoperability with userspace or other implementations.

## `sources/bpf-next/net/ipv6/seg6_iptunnel.c`
- Purpose: SRv6 lightweight tunnel implementation for inline insertion, IPv6/IP encapsulation, L2 encapsulation, and reduced-SRH variants.
- Important symbols/config: `struct seg6_lwt` with separate input/output `dst_cache`s and optional per-route `tunsrc`; `seg6_build_state`, `seg6_do_srh`, `__seg6_do_srh_inline`, `__seg6_do_srh_encap`, `seg6_do_srh_encap_red`, `seg6_input`, `seg6_output`. Accepted netlink attrs are `SEG6_IPTUNNEL_SRH` and optional `SEG6_IPTUNNEL_SRC`; modes are `INLINE`, `ENCAP`, `ENCAP_RED`, `L2ENCAP`, `L2ENCAP_RED`.
- Dependencies: IPv6 routing/output helpers, netfilter hooks, dst cache, per-net SRv6 tunnel source from `seg6.c`, and optional HMAC generation from `seg6_hmac.c`.
- Integration role: this is the SRv6 datapath lwt module registered under `LWTUNNEL_ENCAP_SEG6`. It rewrites packets according to the configured mode, resolves/caches the next route after rewrite, and participates in both ingress and egress redirection.
- Risks: mode-specific skb surgery is complex: preserving headers, computing outer flowlabel, handling offloads, keeping `IP6CB(skb)->iif` for non-IPv6 payloads, and avoiding dst cache loops by comparing `lwtstate`. Reduced-SRH logic has a special fast path that skips the SRH entirely when only one SID remains and no HMAC is present.
- Study notes: `set_tun_src` documents source-address precedence clearly: per-route, then per-netns, then dynamic resolution. The most important split is between `seg6_do_srh` mode dispatch and the three concrete transforms: inline, full encap, and reduced encap.
