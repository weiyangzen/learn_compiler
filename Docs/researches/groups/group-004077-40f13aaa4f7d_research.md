## `sources/bpf-next/net/ipv6/ah6.c`
- Purpose: IPv6 IPsec AH transform implementation for XFRM. It authenticates immutable parts of outbound packets and verifies/removes AH on inbound packets.
- Important symbols: `struct tmp_ext` saves/restores mutable IPv6 header/ext-header state; `AH_SKB_CB()` stores temporary crypto workspace on the skb; `ipv6_clear_mutable_options()` zeroes mutable TLV data and rewrites routing/home-address semantics before hashing; `ah6_output()` / `ah6_input()` are the main data paths; `ah6_init_state()` allocates `struct ah_data`, crypto hash state, and computes `header_len`.
- Dependencies: XFRM state/mode handling, async hash API (`crypto_ahash_*`), skb scatter-gather helpers, IPv6 extension-header parsing helpers, ICMPv6 PMTU/redirect handling, optional MIP6 support via `CONFIG_IPV6_MIP6`.
- Integration role: registered as `xfrm_type` and `xfrm6_protocol` for `IPPROTO_AH`; outbound path inserts/authenticates AH, inbound path verifies ICV then removes AH so upper layers see the original packet layout.
- Risks: correctness depends on exact treatment of mutable fields and extension headers; ESN handling adds extra authenticated data and header shuffling; async completion paths must free/restore state exactly once; several assumptions rely on prior validation of routing/home-address headers.
- Study notes: compare `ipv6_rearrange_rthdr()` and `ipv6_rearrange_destopt()` with RFC behavior, then trace how `skb_push`, `skb_network_header_len`, and `__skb_pull` reshape packet memory around AH insertion/removal.

## `sources/bpf-next/net/ipv6/anycast.c`
- Purpose: socket- and device-level IPv6 anycast membership management, including route/list bookkeeping and `/proc/net/anycast6` reporting.
- Important symbols: `ipv6_sock_ac_join()` / `ipv6_sock_ac_drop()` manage per-socket membership lists; `__ipv6_dev_ac_inc()` / `__ipv6_dev_ac_dec()` manage per-device `ifacaddr6` objects, routes, and solicited-node joins; global hash `inet6_acaddr_lst[]` accelerates address lookups.
- Dependencies: `inet6_dev`, per-net namespace state, FIB6 route allocation/deletion, address configuration helpers (`addrconf_*`), rtnetlink notifications, RCU plus `idev->lock` and `acaddr_hash_lock`.
- Integration role: supports user-visible anycast joins from sockets, maintains device anycast routes and neighbor-discovery side effects, and provides lookup helpers used elsewhere (`ipv6_chk_acast_addr*`).
- Risks: mixed refcount/RCU lifetime management around `ifacaddr6`; host/router behavior diverges based on forwarding flags; route/interface selection for `ifindex == 0` is policy-sensitive and can fail differently for hosts vs routers.
- Study notes: follow the lifetime of `aca` from `aca_alloc()` to `aca_put()`, and note that list insertion happens under `idev->lock` but global visibility also depends on hash insertion and route installation order.

## `sources/bpf-next/net/ipv6/calipso.c`
- Purpose: CALIPSO (RFC 5570) option handling for IPv6 security labels, including DOI registration, socket/request/packet option mutation, and label-mapping cache.
- Important symbols: DOI registry (`calipso_doi_*`), cache buckets/entries (`calipso_map_cache_*`), option generation/parsing (`calipso_genopt()`, `calipso_opt_find()`, `calipso_opt_insert()`, `calipso_opt_del()`), and NetLabel integration via `struct netlbl_calipso_ops ops`.
- Dependencies: NetLabel security attributes/cache APIs, IPv6 hop-by-hop option layout, CRC-CCITT validation, RCU/list/refcount primitives, socket IPv6 tx options, request sockets, skb header mutation helpers.
- Integration role: exposes CALIPSO operations to NetLabel, lets sockets and SYN request sockets carry CALIPSO hop options, and lets packet paths add/remove/interpret CALIPSO labels.
- Risks: option-length/alignment math is subtle; cache code appears to hash/check different byte ranges (`calipso_cache_check()` uses key bytes starting after TLV header, while `calipso_cache_add()` computes hash from `calipso_ptr`), which is worth verifying; DOI removal invalidates the entire cache, so reader/update ordering matters.
- Study notes: read `calipso_opt_find()` carefully because it defines overwrite/delete behavior for existing hop options; then compare socket, request-socket, and skb mutation paths to see how one encoding routine serves all three.

## `sources/bpf-next/net/ipv6/datagram.c`
- Purpose: shared IPv6 datagram helpers for UDP/RAW-style sockets: connect, cached dst refresh, ancillary data send/receive, and error-queue handling.
- Important symbols: `ip6_datagram_flow_key_init()` builds `flowi6`; `ip6_datagram_dst_update()` refreshes route cache and optionally fixes bound source addresses; `__ip6_datagram_connect()` handles IPv6 and v4-mapped connect logic; `ipv6_recv_error()` / `ipv6_recv_rxpmtu()` expose error and PMTU queues; `ip6_datagram_send_ctl()` parses IPv6 cmsgs.
- Dependencies: IPv6 routing and flowlabel logic, tx option handling, IPv4-mapped compatibility paths, reuseport rehashing, error queue infrastructure, ancillary control-message parsers, capability checks for raw extension-header injection.
- Integration role: central library code reused by IPv6 datagram protocols for route setup, socket state transitions, PMTU/error reporting, and per-send control message overrides.
- Risks: control-message parsing mixes modern and RFC2292 legacy APIs; route and source-address updates must keep IPv4-mapped and IPv6 socket fields coherent; extension-header cmsgs are privilege-gated and structurally validated but still easy to misuse.
- Study notes: trace `__ip6_datagram_connect()`’s rollback path on route failure, and inspect `ip6_datagram_recv_specific_ctl()` to see how incoming extension headers are reparsed into cmsgs in wire order.

## `sources/bpf-next/net/ipv6/esp6.c`
- Purpose: IPv6 IPsec ESP transform implementation for XFRM, including encryption/decryption, optional UDP/TCP encapsulation, ESN handling, and state initialization.
- Important symbols: temp-workspace helpers (`esp_alloc_tmp()`, `esp_tmp_*()`), ESN header shims (`esp_output_set_esn()`, `esp_input_set_header()`), outbound split path (`esp6_output_head()`, `esp6_output_tail()`), inbound path (`esp6_input()`, `esp6_input_done2()`), and crypto init (`esp_init_aead()`, `esp_init_authenc()`, `esp6_init_state()`).
- Dependencies: AEAD/authenc crypto APIs, XFRM state/offload helpers, skb SG conversion, NAT-T UDP encapsulation, optional `CONFIG_INET6_ESPINTCP`, IPv6 PMTU/redirect ICMP handling.
- Integration role: registered as IPv6 `xfrm_type`/`xfrm6_protocol` for `IPPROTO_ESP`; performs packet transformation around the generic XFRM pipeline and supports encapsulated ESP transport modes.
- Risks: ESN handling temporarily rewrites ESP headers and must restore them on both sync and async paths; scatterlist source/destination divergence requires manual frag-page unref; transport/tunnel/BEET header accounting depends on crypto IV/auth sizes and encapsulation type.
- Study notes: the cleanest reading order is `esp6_output()` -> `esp6_output_head()` -> `esp6_output_tail()` -> completion callbacks, then mirror that with `esp6_input()` -> `esp6_input_done2()`.

## `sources/bpf-next/net/ipv6/esp6_offload.c`
- Purpose: GRO/GSO and XFRM device offload glue for IPv6 ESP.
- Important symbols: `esp6_gro_receive()` attaches inbound packets to XFRM/GRO state, `esp6_gso_segment()` segments outbound ESP GSO packets, `esp6_xmit()` prepares hardware/software offload transmission, and `esp6_input_tail()` finishes inbound processing after crypto offload.
- Dependencies: `xfrm_offload`, secpath management, IPv6 offload registration, generic GSO/GRO callbacks, ESP core helpers from `esp6.c`, hardware feature flags like `NETIF_F_HW_ESP`.
- Integration role: bridges the generic offload framework with IPv6 ESP semantics, including extension-header scanning to find the ESP `nexthdr` slot and preserving sequence-number state for segmented packets.
- Risks: feature negotiation is easy to get wrong; software fallback and HW-offload paths diverge in when they add trailer/auth data; GRO path mutates secpath/XFRM bookkeeping and assumes a valid SPI lookup before handing to `xfrm_input()`.
- Study notes: compare `esp6_xmit()` with `esp6_output()` in the core file to see what work is skipped or deferred when HW offload is active.

## `sources/bpf-next/net/ipv6/exthdrs.c`
- Purpose: IPv6 extension-header receive-side processing and outbound header construction/duplication.
- Important symbols: `ip6_parse_tlv()` validates TLV options and dispatches known handlers; receive handlers include `ipv6_destopt_rcv()`, `ipv6_rthdr_rcv()`, `ipv6_srh_rcv()`, `ipv6_rpl_srh_rcv()`, and hop handlers for RA/IOAM/Jumbo/CALIPSO; outbound helpers include `ipv6_push_*()`, `ipv6_renew_options()`, and `__fl6_update_dst()`.
- Dependencies: ICMPv6 error generation, CALIPSO, SRv6/RPL/IOAM subsystems, optional MIP6/XFRM checks, IPv6 txoption structures, protocol registration via `inet6_add_protocol()`.
- Integration role: this is the main extension-header execution engine: it validates/acts on inbound routing/destination/hop-by-hop headers and provides common builders/copy-on-write helpers for outbound tx options.
- Risks: parser limits depend on sysctls and must avoid overruns; receive paths can reroute and reinject packets, including loopback recursion with hop-limit decrement; option-building code assumes caller reserved exact headroom and that header types/ordering are valid.
- Study notes: separate the file mentally into “receive parser/handlers” and “transmit constructors”. `ipv6_renew_options()` and `__ipv6_fixup_options()` are especially important for socket option mutation elsewhere in the stack.

## `sources/bpf-next/net/ipv6/exthdrs_core.c`
- Purpose: low-level reusable IPv6 extension-header parsing helpers, kept separate so static or partial IPv6 builds can still use them.
- Important symbols: `ipv6_ext_hdr()` classifies well-known extension headers; `ipv6_skip_exthdr()` walks headers to the next transport/unparsable header; `ipv6_find_tlv()` finds a TLV inside an option header; `ipv6_find_hdr()` is the more featureful search routine used by callers needing fragment/auth/routing semantics.
- Dependencies: only core IPv6 header definitions and skb header accessors; exported broadly with `EXPORT_SYMBOL*`.
- Integration role: utility layer used by ICMP, routing, encapsulation, and option-processing code whenever they need to inspect header chains without fully consuming them.
- Risks: comments explicitly acknowledge RFC-ordering violations for pragmatic parsing; behavior around fragments and AH is special-cased and easy to misread if a caller expects full semantic processing instead of structural skipping.
- Study notes: `ipv6_skip_exthdr()` is the minimal helper; `ipv6_find_hdr()` adds policy flags and fragment semantics. Distinguish them before following callers.

## `sources/bpf-next/net/ipv6/exthdrs_offload.c`
- Purpose: registers routing, destination-options, and hop-by-hop headers as IPv6 GSO extension-header offload types.
- Important symbols: three static `net_offload` descriptors with `INET6_PROTO_GSO_EXTHDR`, plus `ipv6_exthdrs_offload_init()` registration/unwind logic.
- Dependencies: IPv6 offload registration API from `ip6_offload.h` / `inet6_add_offload()`.
- Integration role: tiny glue layer so the offload/GSO stack treats these IPv6 extension headers correctly during segmentation.
- Risks: minimal logic here; main concern is registration ordering and unwind correctness if one add fails.
- Study notes: this file is intentionally narrow; its meaning is mostly in the flag value and the protocol numbers it binds.

## `sources/bpf-next/net/ipv6/fib6_notifier.c`
- Purpose: IPv6 wrapper for generic FIB notifier infrastructure.
- Important symbols: `call_fib6_notifier()` / `call_fib6_notifiers()` stamp `AF_INET6`; `fib6_seq_read()` combines table and rule sequence numbers; `fib6_dump()` emits rules then tables; `fib6_notifier_init()` registers per-net notifier ops.
- Dependencies: generic fib notifier core, IPv6 FIB table/rule dump and sequence helpers, per-net namespace storage in `net->ipv6.notifier_ops`.
- Integration role: allows clients of the FIB notifier API to subscribe to IPv6 route/rule updates with correct family tagging and dump sequencing.
- Risks: sequencing correctness depends on summing both table and rule sequence sources; per-net init/exit must match registration lifecycle.
- Study notes: this is a thin adapter; the key behavior is the ordering of rule dump before table dump and the family assignment before generic notifier calls.

## `sources/bpf-next/net/ipv6/fib6_rules.c`
- Purpose: IPv6 policy-routing rule implementation on top of generic `fib_rules`.
- Important symbols: `struct fib6_rule` extends `fib_rule` with IPv6 src/dst prefixes, flowlabel, DSCP, and masks; `fib6_lookup()` / `fib6_rule_lookup()` choose between fast-path default tables and full rule evaluation; rule callbacks include `fib6_rule_match()`, `fib6_rule_action()`, `fib6_rule_suppress()`, `fib6_rule_configure()`, and `fib6_rule_fill()`.
- Dependencies: generic fib_rules core, IPv6 FIB tables/routes, DSCP helpers, l3mdev flow adjustment, netlink rule attributes, per-net registration via `pernet_operations`.
- Integration role: backs `ip -6 rule` policy routing and provides the rule-aware lookup path used when custom IPv6 rules exist.
- Risks: dual semantics for legacy TOS vs explicit DSCP are subtle (`dscp_full` guards ambiguity); source-address-dependent rules may defer matching until a route candidate provides a suitable source; fast-path bypasses generic rules when only default local/main rules exist.
- Study notes: follow `fib6_rule_configure()` and `fib6_rule_match()` together to see how user netlink attributes become runtime matching state, then inspect `fib6_lookup()` for the optimization split.

## `sources/bpf-next/net/ipv6/fou6.c`
- Purpose: IPv6 Foo-over-UDP/GUE tunnel encapsulation support and ICMPv6 error demux for encapsulated traffic.
- Important symbols: `fou6_build_udp()` computes IPv6 UDP checksum and header; `fou6_build_header()` / `gue6_build_header()` wrap generic FOU/GUE builders; `gue6_err()` parses returned ICMPv6 errors and dispatches them to the inner protocol’s `err_handler`; module init registers `ip6_tnl_encap_ops`.
- Dependencies: generic FOU/GUE helpers, IPv6 tunnel encapsulation registry, UDP tunnel support, inet6 protocol table lookup for error handling, gated by `CONFIG_IPV6_FOU_TUNNEL`.
- Integration role: provides the IPv6-specific pieces needed for FOU/GUE tunnel endpoints to build outer UDP headers and propagate ICMP errors back to the tunneled protocol.
- Risks: error parsing has multiple header formats (GUE v0 full header, v1 direct encapsulation); unsupported direct UDP-in-GUE recursion is explicitly rejected; configuration compile guards mean behavior differs sharply when IPv6 FOU is disabled.
- Study notes: the most informative path is `gue6_err()`, since it shows how the tunnel layer recovers the inner protocol context from an ICMPv6 error packet.

## `sources/bpf-next/net/ipv6/icmp.c`
- Purpose: core ICMPv6 receive, reply, and error-generation implementation, including rate limiting, echo handling, notifier delivery, and sysctl exposure.
- Important symbols: per-CPU control sockets `ipv6_icmp_sk`; outbound path via `icmp6_send()` and `icmpv6_push_pending_frames()`; inbound dispatch via `icmpv6_rcv()`; error delivery via `icmpv6_notify()`; echo replies via `icmpv6_echo_reply()`; RFC4884-style extension support via `icmp6_ext_*`; sysctl table template at the end.
- Dependencies: IPv6 routing, XFRM policy checks, raw/ping sockets, ND/MLD/SEG6 handlers, error queue and flow helpers, ICMP global/per-host rate limiting, optional MIP6 address swapping.
- Integration role: central IPv6 control-plane endpoint registered as `inet6_protocol` for `IPPROTO_ICMPV6`, and the stack-wide helper for sending ICMPv6 errors from other modules.
- Risks: many policy gates interact: multicast/anycast rules, “no errors in response to errors”, route/XFRM lookup, and rate limiting; extension-object generation clones and rewrites skb content; reply source-address choice depends on routing, scope, and sysctls.
- Study notes: read `icmp6_send()` slowly; it is the policy-heavy heart of the file. Then map how `icmpv6_rcv()` categorizes message types and hands them to protocol-specific subsystems.

## `sources/bpf-next/net/ipv6/ila/Makefile`
- Purpose: Kbuild manifest for the IPv6 ILA module.
- Important symbols/configuration: `obj-$(CONFIG_IPV6_ILA) += ila.o` gates the module on `CONFIG_IPV6_ILA`; `ila-objs := ila_main.o ila_common.o ila_lwt.o ila_xlat.o` defines the composite object list.
- Dependencies: Kbuild only; actual implementation depends on the listed object files.
- Integration role: ties the ILA subsystem into kernel build selection and defines its object composition.
- Risks: build-only file; the visible risk is that understanding the module is incomplete here because `ila_xlat.o` is referenced but not present in the prompt.
- Study notes: use this as the top-level map for the `ila/` subtree: generic netlink + per-net setup in `ila_main.c`, checksum/address rewrite logic in `ila_common.c`, and lwtunnel integration in `ila_lwt.c`.

## `sources/bpf-next/net/ipv6/ila/ila.h`
- Purpose: shared internal header for the ILA subsystem, defining address formats, per-net state, helper APIs, and cross-file declarations.
- Important symbols: `struct ila_locator`, `struct ila_identifier`, `struct ila_addr` model the split locator/identifier IPv6 address format; `CSUM_NEUTRAL_FLAG` and `compute_csum_diff8()` support checksum-neutral translation; `struct ila_params` carries rewrite parameters; `struct ila_net` stores per-net translation hash state.
- Dependencies: IPv6 address types, checksum helpers, generic netlink, lwtunnel-facing declarations, UAPI constants from `uapi/linux/ila.h`.
- Integration role: the type contract shared by control plane, lwtunnel path, and translation logic.
- Risks: `struct ila_identifier` uses endian-sensitive bitfields for `type` and `csum_neutral`; any reasoning about on-wire format must account for that explicitly.
- Study notes: understand `ila_addr` first: the destination IPv6 address is treated as `{ locator, identifier }`, and most later code mutates only the locator while preserving identifier semantics.

## `sources/bpf-next/net/ipv6/ila/ila_common.c`
- Purpose: common ILA locator rewrite and checksum-adjustment logic used by data-path hooks.
- Important symbols: `ila_init_saved_csum()` precomputes locator diff when both old/new locators are known; `ila_csum_adjust_transport()` updates TCP/UDP/ICMPv6 transport checksums after destination rewrite; `ila_csum_do_neutral_fmt()` / `_nofmt()` adjust identifier-embedded checksum compensation; `ila_update_ipv6_locator()` is the main rewrite entry point.
- Dependencies: IPv6 header access, checksum replacement helpers, transport-header structures, ILA structs/constants from `ila.h` and UAPI.
- Integration role: this is the packet mutation core behind ILA translation, encapsulating checksum policy modes and the final locator overwrite.
- Risks: behavior depends heavily on `csum_mode`; formatted-address mode toggles the checksum-neutral bit and rewrites an embedded adjust field, so incorrect caller assumptions about address formatting could corrupt packets.
- Study notes: compare the three checksum modes in `ila_update_ipv6_locator()`; the rest of the file exists mainly to support those branches.

## `sources/bpf-next/net/ipv6/ila/ila_lwt.c`
- Purpose: lwtunnel integration for ILA, letting routes apply locator translation on output or input.
- Important symbols: `struct ila_lwt` adds `dst_cache`, connection state, and hook direction; `ila_output()` rewrites destination and optionally resolves/caches a post-translation route; `ila_input()` handles input-hook translation; `ila_build_state()` parses netlink attributes into `lwtunnel_state`; `ila_encap_ops` registers the lwtunnel backend.
- Dependencies: lwtunnel API, IPv6 routing/XFRM lookup, dst cache, ILA checksum/rewrite helpers, netlink attribute parsing, `fib6_config` for route destination context.
- Integration role: connects ILA’s address-rewrite semantics to route-based forwarding hooks rather than only a standalone translation table.
- Risks: route caching must avoid lwtstate reference loops; build-state validation depends on destination prefix length and identifier format/type; output and input hook modes invert the `sir2ila` translation direction.
- Study notes: `ila_build_state()` is the policy gate, while `ila_output()` is the packet path. Read them together to understand what configurations are actually allowed.

## `sources/bpf-next/net/ipv6/ila/ila_main.c`
- Purpose: top-level ILA module initialization, per-net lifecycle, and generic netlink family registration.
- Important symbols: `ila_nl_family` defines the userspace API surface; `ila_nl_ops[]` maps add/del/flush/get commands to translation-table handlers; per-net hooks `ila_init_net()`, `ila_pre_exit_net()`, `ila_exit_net()` delegate to xlat code; module init registers per-net state, netlink family, and lwtunnel ops.
- Dependencies: generic netlink, per-net generic storage, the translation subsystem (`ila_xlat_*`, not shown here), and `ila_lwt_*`.
- Integration role: control-plane entry point for the ILA subsystem and the owner of module-wide registration ordering.
- Risks: visible functionality is incomplete without `ila_xlat.c`; shutdown order matters because per-net translation teardown, netlink family removal, and lwtunnel unregister must remain consistent.
- Study notes: this file is mostly orchestration. The real data path lives in `ila_common.c`/`ila_lwt.c`, while the missing `ila_xlat.c` likely implements the generic-netlink-managed translation table.
