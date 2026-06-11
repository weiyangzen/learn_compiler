## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipmark.c`
- Purpose: implements the `hash:ip,mark` ipset type as a loadable netfilter/ipset module, with separate IPv4 and IPv6 element layouts keyed by address plus skb mark.
- Important symbols: `hash_ipmark4_elem`, `hash_ipmark6_elem`; `hash_ipmark{4,6}_{kadt,uadt}` for packet-path vs netlink-path ADT operations; module registration via `hash_ipmark_type`; revision window `0..3`, with bucket/initval-era features enabled at rev 3.
- Configuration and dependencies: relies on `ip_set_hash_gen.h` after defining `HTYPE`, `MTYPE`, `HOST_MASK`, and `IP_SET_HASH_WITH_MARKMASK`; uses netlink attribute policies for `MARKMASK`, sizing, timeout, counters/comment/skbinfo extensions.
- Integration role: kernel fast path extracts `skb->mark`, masks it with per-set `markmask`, then dispatches to generic hash ADT handlers; userspace path supports single entry, IPv4 ranges, and IPv4 CIDR expansion, while IPv6 intentionally forbids ranges and only accepts full-host CIDR (`128`).
- Risks: masked mark can collapse many logical inputs to one key; `e.mark == 0 && e.ip == 0` is rejected on userspace insert, so all-zero tuples are invalid; range expansion is bounded by `IPSET_MAX_RANGE` and resumes through `h->next` on `-ERANGE`.
- Study notes: `*_data_next` is meaningful only for resumable range iteration; IPv6 `data_next` is empty because no address range retry path exists here.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipport.c`
- Purpose: implements `hash:ip,port`, storing IP + transport port + protocol for IPv4/IPv6, with netmask/bitmask support added through the generic hash layer.
- Important symbols: `hash_ipport{4,6}_elem`; `IP_SET_HASH_WITH_NETMASK` and `IP_SET_HASH_WITH_BITMASK`; `hash_ipport{4,6}_{kadt,uadt}`; `hash_ipport_type` advertises revisions `0..7`, where rev 7 adds bitmask support.
- Dependencies: `ip_set_getport.h` supplies L4 extraction helpers; `ip_set_hash_gen.h` provides generated create/hash plumbing; userspace policies accept `NETMASK`, `BITMASK`, port ranges, timeout, counters/comments/skbinfo.
- Integration role: packet path extracts L3 + L4 tuple from skb and masks address with configured bitmask; userspace path validates proto, normalizes non-port protocols by zeroing `port`, and expands IPv4 by IP and/or port ranges, while IPv6 supports only port ranges.
- Risks: missing `PROTO` is fatal; protocols without ports still key on proto and zero port, so caller assumptions about port significance can be wrong; masked IPv4/IPv6 addresses that become all-zero are rejected.
- Study notes: retry state only stores `next.ip`/`next.port`, matching the nested iteration order; `IPPROTO_ICMP`/`IPPROTO_ICMPV6` are treated as special cases alongside true port-bearing protocols.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipportip.c`
- Purpose: implements `hash:ip,port,ip`, keyed by source-like IP, protocol/port, and second IP dimension.
- Important symbols: `hash_ipportip{4,6}_elem`; `hash_ipportip{4,6}_{kadt,uadt}`; `hash_ipportip_type` with dimensions `IPSET_DIM_THREE` and features `IP`, `PORT`, `IP2`.
- Dependencies: packet parsing from `ip_set_getport.h`; generic hash machinery from `ip_set_hash_gen.h`; netlink policies admit `IP`, `IP2`, optional `IP_TO`/`CIDR`/`PORT_TO`, plus extension attributes.
- Integration role: packet path reads one IP from `DIM_ONE`, port/proto from `DIM_TWO`, and second IP from `DIM_THREE`; userspace path supports IPv4 expansion over first-IP and port ranges, but IPv6 only over port ranges.
- Risks: no mask/bitmask behavior here, so exact tuple matching only; missing or invalid proto aborts inserts; large Cartesian products of IPv4 range × port range are capped by `IPSET_MAX_RANGE`.
- Study notes: second IP is never range-expanded in this file; `data_next` only preserves state needed to resume outer dimensions.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipportnet.c`
- Purpose: implements `hash:ip,port,net`, where the third dimension is a network/prefix rather than a host, and supports `nomatch`.
- Important symbols: packed element fields `cidr:7` and `nomatch:1`; feature macros `IP_SET_HASH_WITH_NETS_PACKED`, `IP_SET_HASH_WITH_PROTO`, `IP_SET_HASH_WITH_NETS`; `hash_ipportnet{4,6}_do_data_match` returns negative match for `nomatch`.
- Dependencies: generic hash generation plus prefix helpers from `pfxlen.h`; netlink policies include `IP2_TO`, `CIDR2`, and `CADT_FLAGS`.
- Integration role: packet path derives default network prefix from generic set state (`h->nets[0].cidr[0]`), masks `ip2`, and tests/adds/deletes against generic hash code; userspace path can expand IPv4 across first-IP range, port range, and second-network range/CIDR decomposition.
- Risks: `nomatch` is encoded via flags shifted into upper bits, so correctness depends on generic flag handling; IPv4 range decomposition over `ip2` uses repeated `ip_set_range_to_cidr` and can explode combinatorially; IPv6 forbids address ranges except `PORT_TO`.
- Study notes: `CIDR2` is stored internally as `cidr - 1`; test operations invert `nomatch` semantics through `ip_set_enomatch`.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_mac.c`
- Purpose: implements `hash:mac`, a MAC-address keyed set with one dimension and optional timeout/counter/comment/skbinfo extensions.
- Important symbols: `hash_mac4_elem` stores `ETH_ALEN` bytes in a union padded for generic hashing; `hash_mac4_{kadt,uadt}`; `IP_SET_PROTO_UNDEF` tells the generator this type has no IP protocol semantics.
- Dependencies: Ethernet helpers from `etherdevice.h`, device type checks from `if_arp.h`/`if_ether.h`, generic hash generation via `ip_set_hash_gen.h`.
- Integration role: kernel path extracts source or destination MAC from the L2 header based on `IPSET_DIM_ONE_SRC`; userspace path accepts binary `IPSET_ATTR_ETHER`; module registers as `hash:mac` with revisions `0..1`.
- Risks: packet-path lookup fails unless skb has a valid Ethernet device/header; zero MAC addresses are rejected in both packet and userspace paths; despite `HOST_MASK` being set to 32 for generator compatibility, this type is not IP-based.
- Study notes: `data_next` is empty because no range retry semantics exist; create policy supports bucketsize/initval only at rev 1.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_net.c`
- Purpose: implements `hash:net`, keyed by network prefix, with `nomatch` support and IPv4 range-to-prefix decomposition.
- Important symbols: `hash_net{4,6}_elem` contains address, `cidr`, and `nomatch`; `IP_SET_HASH_WITH_NETS`; `hash_net{4,6}_do_data_match`, `data_netmask`, and `data_set/reset_flags`.
- Dependencies: `pfxlen.h` for prefix decomposition helpers and netmask tables; generic hash support from `ip_set_hash_gen.h`.
- Integration role: packet path derives default prefix length from generic set metadata and masks packet source/destination IP; userspace path supports exact network insert/test for IPv6 and exact/range insert for IPv4.
- Risks: all `/0` prefixes are rejected in this revision path for both families (`!e.cidr` invalid); `nomatch` flips semantics during testing; IPv4 range decomposition may create many CIDR blocks and hits `IPSET_MAX_RANGE`.
- Study notes: kernel test forces host-prefix matching (`/32` or `/128`) to probe stored network hierarchy; IPv4 retry stores only the next starting IP because CIDR is recomputed from remaining range.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_netiface.c`
- Purpose: implements `hash:net,iface`, matching a network plus interface name, with optional `physdev`, wildcard interface prefix matching, `/0` support, and `nomatch`.
- Important symbols: split hashed/full element structs (`*_elem_hashed` vs `*_elem`) so the interface string is not part of fixed key length supplied to the generator; `IP_SET_HASH_WITH_MULTI` and `HKEY_DATALEN` enable multi-match handling; `STRSCPY`, `get_physindev_name`, `get_physoutdev_name`.
- Dependencies: bridge netfilter helpers when `CONFIG_BRIDGE_NETFILTER` is enabled; generic hash layer; netlink policies for `IFACE`, `CIDR`, and `CADT_FLAGS`.
- Integration role: packet path extracts IP and either logical in/out interface or bridge physical interface depending on `IPSET_FLAG_PHYSDEV`; userspace path inserts/tests exact or wildcarded interface names and can expand IPv4 ranges into CIDR blocks.
- Risks: wildcard comparison is prefix-based `strncmp(..., strlen(ip1->iface))`, so stored wildcard string length defines match domain; empty interface names are rejected; physdev path silently depends on bridge-netfilter availability and skb bridge metadata.
- Study notes: `++*multi` inside equality indicates the generic layer may use multiplicity/order-sensitive comparisons for same hashed key; `/0` is allowed here because `IP_SET_HASH_WITH_NET0` is enabled.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_netnet.c`
- Purpose: implements `hash:net,net`, a two-network tuple with optional `nomatch`, plus set-level `NETMASK`/`BITMASK` filtering.
- Important symbols: compact dual-address/dual-cidr element layouts (`ipcmp`, `ccmp`) for cheap equality; `IPSET_NET_COUNT 2`; `hash_netnet{4,6}_init`, `data_reset_elem`, `data_netmask(inner)`; revisions `0..4`.
- Dependencies: generic hash layer configured with `IP_SET_HASH_WITH_NETS`, `IP_SET_HASH_WITH_NETMASK`, and `IP_SET_HASH_WITH_BITMASK`; prefix helpers from `pfxlen.h`.
- Integration role: packet path reads two IP dimensions, applies per-dimension stored CIDR defaults plus global bitmask/netmask filtering, then dispatches to generated hash code; userspace path supports IPv4 range decomposition for both dimensions and exact/CIDR-based IPv6 inserts.
- Risks: IPv4 `IP_TO`/`IP2_TO` ranges can expand multiplicatively across both dimensions; bitmask application can turn a full-host IPv6 address into all-zero, which is explicitly rejected when `cidr[0] == HOST_MASK`; `nomatch` semantics again invert tests.
- Study notes: the “inner” boolean in `data_netmask` makes the generic code reusable for either dimension; `data_reset_elem` restores the second network while iterating the first.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_netport.c`
- Purpose: implements `hash:net,port`, combining a network prefix with protocol/port and `nomatch`.
- Important symbols: packed `cidr:7` + `nomatch:1`; feature macros `IP_SET_HASH_WITH_PROTO`, `IP_SET_HASH_WITH_NETS`, `IP_SET_HASH_WITH_NETS_PACKED`; `hash_netport{4,6}_{kadt,uadt}`.
- Dependencies: `ip_set_getport.h` for transport parsing, `pfxlen.h` for range-to-CIDR, generic hash generator for the actual table mechanics.
- Integration role: kernel path uses the set’s default stored network prefix and packet L4 tuple; userspace path validates proto, normalizes non-port protocols, supports IPv4 IP and port range expansion, and IPv6 port-only expansion.
- Risks: internal `cidr` stores `prefix-1`, so off-by-one logic is pervasive; `PORT_TO` without a port-bearing protocol has no effect; test path uses `ip_set_enomatch`, so callers must understand negative-match entries.
- Study notes: IPv4 iteration first decomposes the address range into CIDRs, then iterates ports for each block; IPv6 path is much simpler because address ranges are unsupported.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_netportnet.c`
- Purpose: implements `hash:net,port,net`, a three-dimensional key of outer network, port/proto, and inner network, with `nomatch`.
- Important symbols: dual-address/dual-cidr element with `port` and `proto`; `IPSET_NET_COUNT 2`, `IP_SET_HASH_WITH_NET0`, `hash_netportnet{4,6}_init`, and custom `hash_netportnet4_range_to_cidr` that preserves `/0`.
- Dependencies: generic hash layer plus `ip_set_getport.h` and prefix helpers; netlink policies allow `IP_TO`, `IP2_TO`, `PORT_TO`, `CIDR`, `CIDR2`, `PROTO`, `CADT_FLAGS`.
- Integration role: packet path reads first IP, L4 tuple, second IP, and masks both addresses using stored default CIDRs; userspace path supports large IPv4 cross-product expansion over outer net range, port range, and inner net range, while IPv6 supports only port-range variation.
- Risks: this file has the highest expansion complexity in the subset; `IPSET_MAX_RANGE` and resumable `h->next` state are critical to avoid unbounded work; `/0` support exists for IPv4 through the custom range helper and generic `NET0` mode.
- Study notes: equality uses combined `ipcmp` and `ccmp` to compare both networks cheaply; `data_reset_elem` exists because generic iteration mutates one dimension at a time.

## `sources/bpf-next/net/netfilter/ipset/ip_set_list_set.c`
- Purpose: implements `list:set`, an ipset whose members are other named ipsets, preserving order and supporting optional before/after placement, timeout, counters/comments/skbinfo.
- Important symbols: `set_elem` holds RCU list links plus referenced `ip_set *`/ID; `set_adt_elem` carries target and relative reference IDs; core operations are `list_set_{k,u}{test,add,del}` and type variant `set_variant`.
- Dependencies: RCU list primitives, per-entry extension helpers from core ipset, set lookup/refcount helpers (`ip_set_get_byname`, `ip_set_put_byindex`, `ip_set_test/add/del`), and timer-based GC for timed-out members.
- Integration role: packet-path test/add/del walks member sets in order and delegates the operation to each child set; userspace path manages the ordered list of child set references and serializes via the nfnetlink mutex; create path installs a type-specific variant instead of using `ip_set_hash_gen.h`.
- Risks: loop prevention only rejects child sets whose type advertises `IPSET_TYPE_NAME`, so semantics rely on that feature bit; timed-out members remain until GC or explicit cleanup pass; ordering operations can fail with `REF_EXIST` when anchor elements are absent.
- Study notes: `list_set_uadd` can replace an expired slot in place; `cancel_gc` both stops the timer and flushes the list to release child-set references before destruction.

## `sources/bpf-next/net/netfilter/ipset/pfxlen.c`
- Purpose: supplies shared prefix-length lookup tables and IPv4 range-to-CIDR conversion utilities for ipset modules.
- Important symbols: `ip_set_netmask_map[]`, `ip_set_hostmask_map[]`, and `ip_set_range_to_cidr`; both tables are exported GPL symbols and populated from the `PREFIXES_MAP` macro.
- Dependencies: `union nf_inet_addr` layout from `pfxlen.h`; byte-order handling via `htonl`; callers depend on helper macros like `ip_set_netmask()` / `ip_set_hostmask()`.
- Integration role: the hash:* modules above call these tables/helpers to mask addresses and to decompose host-order IPv4 ranges into minimal CIDR blocks.
- Risks: `ip_set_range_to_cidr` only handles IPv4 host-order `u32` inputs; `/0` is not returned by the generic helper, so callers that need full-range `/0` must special-case it, as `hash_netportnet4_range_to_cidr` does.
- Study notes: hostmask and netmask tables share the same raw constants but are interpreted differently by caller-side helpers/macros.

## `sources/bpf-next/net/netfilter/ipvs/Kconfig`
- Purpose: Kconfig surface for IPVS core, protocol modules, schedulers, helper modules, and sizing/debug knobs.
- Important symbols/configuration: top-level `IP_VS`; optional `IP_VS_IPV6`, `IP_VS_DEBUG`, `IP_VS_TAB_BITS`; protocol toggles for TCP/UDP/AH/ESP/SCTP; scheduler tristates (`RR`, `WRR`, `LC`, `WLC`, `FO`, `OVF`, `LBLC`, `LBLCR`, `DH`, `SH`, `MH`, `SED`, `NQ`, `TWOS`); helper configs `IP_VS_FTP`, `IP_VS_NFCT`, `IP_VS_PE_SIP`; scheduler table-size tunables `IP_VS_SH_TAB_BITS` and `IP_VS_MH_TAB_INDEX`.
- Dependencies: core depends on `INET`, `NETFILTER`, and conntrack availability; IPv6 support selects `NF_DEFRAG_IPV6`; SCTP selects `NET_CRC32C`; FTP helper depends on conntrack/NAT/FTP tracker; SIP persistence depends on UDP and SIP conntrack.
- Integration role: drives which objects the Makefile links into `ip_vs.o` or as separate modules, and exposes memory/performance tradeoffs such as connection table size.
- Risks: `IP_VS_TAB_BITS` directly impacts memory footprint and collision rate; enabling helpers pulls in conntrack/NAT dependencies and changes runtime behavior.
- Study notes: the help text documents supported load-balancing methods and explains that `conn_tab_bits` can also be overridden at module/kernel-command-line time.

## `sources/bpf-next/net/netfilter/ipvs/Makefile`
- Purpose: maps Kconfig selections to the IPVS core composite object and to optional scheduler/helper modules.
- Important symbols/configuration: `ip_vs-objs` always includes core files like `ip_vs_conn.o`, `ip_vs_core.o`, `ip_vs_ctl.o`, `ip_vs_sched.o`, `ip_vs_xmit.o`, `ip_vs_app.o`, `ip_vs_sync.o`, `ip_vs_est.o`, `ip_vs_proto.o`, `ip_vs_pe.o`; protocol-specific pieces are accumulated in `ip_vs_proto-objs-y`; conntrack extras in `ip_vs-extra_objs-y`.
- Dependencies: object inclusion is driven by `CONFIG_IP_VS_*` symbols from Kconfig; `obj-$(CONFIG_IP_VS)` builds `ip_vs.o`; schedulers/helpers/persistence engines are separate module targets.
- Integration role: confirms that `ip_vs_app.c` and `ip_vs_conn.c` are part of the core IPVS object, while most schedulers/helpers remain individually selectable modules.
- Risks: build composition is conditional, so code paths in core files may compile with or without supporting protocol/helper objects; missing config selections can leave registered hooks unavailable.
- Study notes: `ip_vs_proto-objs-y` being folded into `ip_vs.o` means protocol handlers are not necessarily standalone modules.

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_app.c`
- Purpose: manages IPVS application helpers (“app modules”), including registration, per-port incarnations, connection binding, packet rewriting hooks, TCP sequence/ack adjustment, and `/proc/net/ip_vs_app`.
- Important symbols: exported APIs `register_ip_vs_app`, `unregister_ip_vs_app`, `register_ip_vs_app_inc`; lifetime helpers `ip_vs_app_inc_new/release/get/put`; packet hooks `ip_vs_app_pkt_{in,out}`; TCP sequence helpers `vs_fix_seq`, `vs_fix_ack_seq`, `vs_seq_update`; per-netns init/cleanup.
- Dependencies: IPVS protocol layer (`ip_vs_proto_get`, protocol `register_app`/`unregister_app` hooks), IPVS connection structs/flags, module refcounting, RCU for deferred incarnation free, procfs seq operations under `CONFIG_PROC_FS`.
- Integration role: app helpers are registered globally per netns, instantiated per protocol/port, then optionally bound to individual `ip_vs_conn` objects; for TCP, helper payload mangling can change packet length and the code tracks seq/ack deltas in both directions.
- Risks: helper lifetime is split between base app objects and per-port incarnations, so refcount/module-use handling is critical; sequence adjustment only applies to TCP and depends on correct `diff` reporting by helper callbacks; unregister assumes callers already quiesced RCU readers.
- Study notes: `register_ip_vs_app` rejects duplicate helper names per netns; procfs lists incarnations, not just base helper types; non-TCP helpers bypass the sequence machinery entirely.

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_conn.c`
- Purpose: implements the IPVS connection table, including hashing, lookup, resize, lifetime management, destination/app binding, procfs iteration, randomized dropping, and per-netns initialization.
- Important symbols: module param `conn_tab_bits`; table globals `ip_vs_conn_tab_size`, `ip_vs_conn_cachep`; hash/key helpers `ip_vs_conn_hashkey*`; mutation helpers `ip_vs_conn_hash`, `ip_vs_conn_unlink`, `ip_vs_conn_fill_cport`; lookup APIs `ip_vs_conn_{in,out}_get*`, `ip_vs_ct_in_get`; resize worker `conn_resize_work_handler`; lifecycle functions `ip_vs_conn_new`, `ip_vs_conn_expire`, `ip_vs_conn_flush`.
- Dependencies: IPVS resizable hash-table abstraction (`ip_vs_rht`), RCU and `hlist_bl` bucket locking, seqcount for safe rehash/resize under concurrent readers, protocol data/app binding, destination management, conntrack integration, procfs, and sysctl-controlled behaviors.
- Integration role: this is the central runtime state store for load-balanced flows and templates. New connections are allocated from a slab, bound to a destination and packet transmitter, optionally bound to an app helper, hashed into possibly double-indexed tables, then looked up on inbound/outbound packet paths.
- Risks: concurrency is the dominant complexity. Rehashing, resizing, and late client-port fill (`IP_VS_CONN_F_NO_CPORT`) all mix RCU, seqcount, bucket locks, and per-connection locks; mistakes here would cause missed lookups or use-after-free. One-packet, template, sync, and no-cport flags each alter lifetime and lookup semantics. Resize work intentionally maintains at most two visible tables and depends on grace periods.
- Study notes: inbound lookups use `hn0` and optionally retry with zero client port; outbound lookups interpret addresses differently depending on forwarding method; `ip_vs_conn_expire` can recursively collapse control/template chains; procfs iterators detect table-generation changes via `conn_tab_changes` to avoid walking stale bucket layouts.
