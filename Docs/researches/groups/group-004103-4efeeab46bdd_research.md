## `sources/bpf-next/net/netfilter/Kconfig`
- Purpose: top-level Kconfig menu for Netfilter core, connection tracking, NAT, `nf_tables`, Xtables, flow tables, netlink interfaces, and the `ipset`/`ipvs` submenus.
- Important configuration structure:
  - Core toggles: `NETFILTER_INGRESS`, `NETFILTER_EGRESS`, `NETFILTER_NETLINK`, `NETFILTER_BPF_LINK`.
  - Stateful path: `NF_CONNTRACK` gates most conntrack helpers, CT netlink, and NAT (`NF_NAT`).
  - Modern rule engine: `NF_TABLES` plus expression modules such as `NFT_CT`, `NFT_NAT`, `NFT_QUEUE`, `NFT_SOCKET`, `NFT_TPROXY`, `NFT_SYNPROXY`.
  - Legacy/compat path: `NETFILTER_XTABLES`, `NETFILTER_XTABLES_LEGACY`, many `NETFILTER_XT_*` targets/matches.
  - Offload path: `NF_FLOW_TABLE`, `NF_FLOW_TABLE_INET`, `NFT_FLOW_OFFLOAD`.
- Dependencies/integration: this file defines the build-time dependency graph later consumed by `net/netfilter/Makefile`. Many symbols `select` lower-level helpers such as defrag, CRC, nfnetlink, socket lookup, NAT redirect/masquerade, and SYN cookies.
- Risks/constraints:
  - Several options are compatibility shims or deprecated (`NOTRACK`, DCCP, legacy tables), so config combinations may keep old behavior alive unintentionally.
  - `select` chains are dense; enabling a user-facing feature often drags in hidden modules and ABI surface.
  - `NFPROTO_INET` mixed-stack behavior is split across IPv4/IPv6 support and ingress special cases.
- Study notes: read this as the authoritative feature matrix. For runtime behavior, pair each symbol here with the corresponding `obj-$(CONFIG_...)` entry in `Makefile` and implementation file.

## `sources/bpf-next/net/netfilter/Makefile`
- Purpose: maps Kconfig symbols to object files and composes multi-object modules for Netfilter core, conntrack/NAT, `nf_tables`, flow tables, Xtables, and `ipset`.
- Important build groupings:
  - `netfilter-objs := core.o nf_log.o nf_queue.o nf_sockopt.o utils.o` builds the core `netfilter.o`.
  - `nf_conntrack-y` and `nf_nat-y` define composite conntrack/NAT modules, with optional BTF-related `*_bpf.o` objects gated by `CONFIG_DEBUG_INFO_BTF{,_MODULES}`.
  - `nf_tables-objs` aggregates core nftables engine pieces plus optional arch/mitigation-specific objects like `nft_set_pipapo_avx2.o` and `nft_ct_fast.o`.
  - `nf_flow_table-objs` groups core, path, offload, XDP, procfs, and optional BTF support.
- Dependencies/integration: this file is the concrete realization of the Kconfig graph. It also shows that `ipset/` and `ipvs/` are delegated as subdirectories, and that `LWTUNNEL` hooks live in Netfilter.
- Risks/constraints:
  - Build outputs vary significantly by architecture (`CONFIG_X86_64`, `!CONFIG_UML`) and debug/BTF settings.
  - Several logical features are split across helper modules; missing one symbol can remove part of a feature path without obvious runtime errors.
  - The presence of `*_bpf.o` sidecars implies BTF-driven integration points that matter for tooling/ABI introspection.
- Study notes: this file is the fastest way to answer “which `.c` files actually back symbol X?” and to spot composite-module boundaries.

## `sources/bpf-next/net/netfilter/core.c`
- Purpose: Netfilter core hook registration/execution layer plus per-net namespace initialization and exported glue hooks for conntrack/NAT/defrag integration.
- Important symbols:
  - Hook storage/RCU lifecycle: `struct nf_hook_entries`, `allocate_hook_entries_size()`, `nf_hook_entries_grow()`, `nf_hook_entries_free()`, `__nf_hook_entries_try_shrink()`.
  - Registration API: `nf_register_net_hook()`, `nf_unregister_net_hook()`, bulk variants, and raw insert/delete helpers.
  - Execution path: `nf_hook_slow()` and `nf_hook_slow_list()`.
  - Integration globals: `nfnl_ct_hook`, `nf_ct_hook`, `nf_nat_hook`, `nf_defrag_v4_hook`, `nf_defrag_v6_hook`.
- Dependencies/integration:
  - Uses RCU plus `nf_hook_mutex` to swap hook arrays safely.
  - Special-cases ingress/egress and `NFPROTO_INET` bridging to per-device hook storage.
  - Updates static jump labels via `nf_hooks_needed` for fast-path hook presence checks.
  - Calls into queueing (`nf_queue()`), conntrack attach/destroy helpers, pernet setup, logging init, and optional lwtunnel init.
- Risks/constraints:
  - Hook ordering is priority-based; BPF hook registrations are forced to unique priorities to avoid ambiguous BPF ordering.
  - Unregistration is non-failing by design; removed hooks are first replaced with `dummy_ops`, then compacted later.
  - Mixed IPv4/IPv6 `NFPROTO_INET` registration is partly transactional: IPv6 failure rolls back IPv4 registration.
  - Concurrency correctness depends on RCU, per-device pointer validity, and correct queue/static-key refcounting.
- Study notes: this is the central runtime dispatcher. To understand packet traversal, start with `nf_hook_slow()`. To understand module attach/detach behavior, follow `__nf_register_net_hook()` / `__nf_unregister_net_hook()`.

## `sources/bpf-next/net/netfilter/ipset/Kconfig`
- Purpose: Kconfig menu for `ipset` core and concrete set implementations.
- Important configuration:
  - `IP_SET` enables the subsystem and selects `NETFILTER_NETLINK`.
  - `IP_SET_MAX` sets the default maximum number of sets, overridable by module parameter `max_sets`.
  - Bitmap families: `IP_SET_BITMAP_IP`, `IP_SET_BITMAP_IPMAC`, `IP_SET_BITMAP_PORT`.
  - Hash families: `IP_SET_HASH_IP`, `IP_SET_HASH_IPMARK`, `IP_SET_HASH_IPPORT*`, `IP_SET_HASH_NET*`, `IP_SET_HASH_MAC`, etc.
  - Collection type: `IP_SET_LIST_SET`.
- Dependencies/integration: these symbols are consumed by `ipset/Makefile`; user space is explicitly expected to use `ipset(8)`, while Netfilter consumers use the `"set"` match and `"SET"` target.
- Risks/constraints:
  - Some types are IPv4-only by description (`bitmap:*` IP variants); others are dual-stack.
  - `IP_SET_MAX` affects kernel memory footprint and namespace initialization behavior.
- Study notes: this file defines the supported set-type surface area; the concrete on-wire protocol and lifecycle live in `ip_set_core.c`.

## `sources/bpf-next/net/netfilter/ipset/Makefile`
- Purpose: build map for the `ipset` subsystem.
- Important build structure:
  - Core module `ip_set.o` is composed from `ip_set_core.o`, `ip_set_getport.o`, and `pfxlen.o`.
  - Bitmap modules are one object each: `ip_set_bitmap_ip.o`, `ip_set_bitmap_ipmac.o`, `ip_set_bitmap_port.o`.
  - Hash modules are emitted per set flavor: `ip_set_hash_ip.o`, `ip_set_hash_ipmac.o`, `ip_set_hash_net*`, etc.
  - `ip_set_list_set.o` builds the list/set collection type.
- Dependencies/integration: confirms the subsystem’s split between a shared core plus per-type modules registered at load time.
- Risks/constraints:
  - Many set types are standalone modules; missing module autoload prevents userspace type creation even if core is loaded.
  - Shared generic headers (`ip_set_bitmap_gen.h`, `ip_set_hash_gen.h`) imply behavior reuse across many module objects.
- Study notes: pair each `obj-$(CONFIG_...)` here with `MODULE_ALIAS("ip_set_*:...")` in implementation files to understand module autoload paths.

## `sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_gen.h`
- Purpose: generic template for bitmap-based `ipset` variants, instantiated by defining `MTYPE` and a small set of type-specific hooks.
- Important symbols:
  - Generic ADT path: `mtype_test()`, `mtype_add()`, `mtype_del()`, `mtype_list()`, `mtype_head()`.
  - Lifecycle: `mtype_gc_init()`, `mtype_gc()`, `mtype_cancel_gc()`, `mtype_destroy()`, `mtype_flush()`.
  - Extension handling: `get_ext()`, `mtype_ext_cleanup()`, `ip_set_match_extensions()`, `ip_set_put_extensions()`.
  - Exported variant table: `static const struct ip_set_type_variant mtype`.
- Dependencies/integration:
  - Relies on per-type callbacks/macros like `mtype_do_add`, `mtype_do_del`, `mtype_do_list`, `mtype_same_set`, `mtype_kadt`, `mtype_uadt`.
  - Integrates tightly with `ip_set_core.c` extension machinery for timeout/counter/comment/skbinfo storage.
- Risks/constraints:
  - Timeout support is split by `IP_SET_BITMAP_STORED_TIMEOUT`; `bitmap:ip,mac` uses a different timeout storage model than plain bitmaps.
  - GC runs under `set->lock` and scans all elements, so large bitmaps may have periodic O(n) maintenance cost.
  - Correctness depends on per-type `id` mapping and `members` bitmap consistency.
- Study notes: this header is the reusable behavioral core for all bitmap set types; read it once, then each concrete `.c` file mainly supplies element encoding and parser logic.

## `sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_ip.c`
- Purpose: implements `bitmap:ip`, a fixed-range IPv4 bitmap set with optional netmask aggregation and extensions.
- Important symbols/configuration:
  - `struct bitmap_ip` stores `members`, range bounds, element count, host grouping (`hosts`), `netmask`, and extension area.
  - Address mapping: `ip_to_id()`, `range_to_mask()`.
  - Userspace/kernel ADT entry points: `bitmap_ip_kadt()` and `bitmap_ip_uadt()`.
  - Creation path: `bitmap_ip_create()` computes range, validates CIDR/netmask, sizes extension storage, and optionally starts GC.
  - Type registration: `bitmap_ip_type`, revisions 0..3.
- Dependencies/integration:
  - Instantiates `ip_set_bitmap_gen.h` via `#define MTYPE bitmap_ip`.
  - Consumes helpers from `ip_set_core` (`ip_set_elem_len`, `ip_set_get_extensions`, timeout helpers).
  - Exposed to module autoload as `MODULE_ALIAS("ip_set_bitmap:ip")`.
- Risks/constraints:
  - IPv4 only (`family = NFPROTO_IPV4`).
  - Range sizing is bounded by `IPSET_BITMAP_MAX_RANGE + 1`; large CIDR/netmask combinations are rejected.
  - `netmask` can collapse multiple IPs into one logical element via `hosts`, so membership semantics are subnet-based, not always per-host.
- Study notes: the interesting part is create-time range math; runtime membership is just bitmap indexing plus generic extension logic.

## `sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_ipmac.c`
- Purpose: implements `bitmap:ip,mac`, mapping IPv4 addresses in a fixed range to optional/required Ethernet MAC bindings.
- Important symbols/configuration:
  - `struct bitmap_ipmac_elem` stores `ether` and `filled` state (`MAC_UNSET`/`MAC_FILLED`).
  - Special timeout mode via `#define IP_SET_BITMAP_STORED_TIMEOUT`: incomplete entries can store a raw timeout before MAC is known.
  - ADT logic: `bitmap_ipmac_do_test()` returns `-EAGAIN` to request kernel-side completion when an IP exists without a MAC.
  - `bitmap_ipmac_kadt()` extracts MAC from Ethernet headers; `bitmap_ipmac_uadt()` accepts optional MAC from netlink.
- Dependencies/integration:
  - Uses the shared bitmap template and extension system.
  - Depends on valid L2 context (`ARPHRD_ETHER`, MAC header set) for kernel-side operations.
  - Registered as `bitmap:ip,mac` with `IPSET_DIM_TWO`.
- Risks/constraints:
  - Kernel tests/adds can fail with `-EINVAL` on non-Ethernet or insufficiently linearized L2 context.
  - Concurrency-sensitive MAC fill path clears the membership bit before overwriting MAC, using memory barriers.
  - Semantics are unusual: an entry may exist first as “IP present, MAC not yet resolved,” then be completed later.
- Study notes: this is the main example of `ipset` using `-EAGAIN` as a control-flow signal back into `ip_set_test()` for element completion.

## `sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_port.c`
- Purpose: implements `bitmap:port`, a fixed-range port set with optional extensions, usable across IPv4/IPv6 packet parsing.
- Important symbols/configuration:
  - `struct bitmap_port` stores first/last port, element count, membership bitmap, and extensions.
  - Port extraction helpers: local `ip_set_get_ip_port()` wraps `ip_set_get_ip4_port()` / `ip_set_get_ip6_port()` and restricts matching to TCP/UDP.
  - ADT entry points: `bitmap_port_kadt()` parses packet L4 ports, `bitmap_port_uadt()` handles port or port-range netlink input.
  - Creation path: `bitmap_port_create()` requires both `PORT` and `PORT_TO`.
- Dependencies/integration:
  - Built on the shared bitmap template.
  - Depends on `ip_set_getport.c` helpers for safe skb parsing.
  - `family = NFPROTO_UNSPEC`, so the set itself is not tied to IPv4 vs IPv6.
- Risks/constraints:
  - Packet-side matching rejects non-TCP/UDP traffic even though helper code can parse ICMP encodings elsewhere.
  - Range is dense: memory scales with the full port interval, not occupancy.
  - User input enforces network-order netlink attributes for ports.
- Study notes: this file shows how `ipset` decouples set storage family (`NFPROTO_UNSPEC`) from per-packet family parsing in `opt->family`.

## `sources/bpf-next/net/netfilter/ipset/ip_set_core.c`
- Purpose: `ipset` subsystem core: type registry, per-net set tables, netlink protocol, sockopt compatibility API, extension storage, and kernel-facing add/del/test entry points.
- Important symbols:
  - Global registries/state: `ip_set_type_list`, `ip_set_type_mutex`, `ip_set_ref_lock`, per-net `struct ip_set_net`.
  - Type lifecycle: `ip_set_type_register()`, `ip_set_type_unregister()`, `find_set_type*()`, `load_settype()`.
  - Extension machinery: `ip_set_extensions[]`, `ip_set_elem_len()`, `ip_set_get_extensions()`, `ip_set_put_extensions()`, `ip_set_match_extensions()`.
  - Set lifecycle: `ip_set_create()`, `ip_set_destroy()`, `ip_set_flush()`, `ip_set_rename()`, `ip_set_swap()`.
  - Runtime APIs: `ip_set_test()`, `ip_set_add()`, `ip_set_del()`, `ip_set_get_byname()`, `ip_set_nfnl_get_byindex()`.
  - Userspace protocol: `ip_set_netlink_subsys_cb[]`, dump logic, protocol/type/header/index lookup commands, and `SO_IP_SET` sockopt compatibility handler.
- Dependencies/integration:
  - Uses nfnetlink subsystem `NFNL_SUBSYS_IPSET`, per-net namespaces, x_tables action params, and RCU/spinlock/refcount coordination.
  - Set-type modules plug in through `struct ip_set_type` and `struct ip_set_type_variant`.
  - Netfilter matches/targets reference sets by stable numeric index into `ip_set_list`.
- Risks/constraints:
  - Reference accounting is subtle: `ref` vs `ref_netlink`, plus destroy/rename/swap rules under `ip_set_ref_lock`.
  - Destroy is two-stage for some cases, using `call_rcu`; full teardown also waits on `rcu_barrier()`.
  - Dumping, resizing, and GC are designed to overlap; bugs here would be concurrency bugs rather than simple logic bugs.
  - ABI surface is large: netlink commands, attribute policies, and legacy sockopt interface must remain coherent.
- Study notes: this is the control-plane center of the subsystem. For behavior, follow: create -> type lookup -> per-type `create`; test/add/del -> per-type `kadt/uadt`; list/save -> dump state machine.

## `sources/bpf-next/net/netfilter/ipset/ip_set_getport.c`
- Purpose: shared helpers to safely extract layer-4 port/type-code information from IPv4/IPv6 skbs, including non-linear buffers.
- Important symbols:
  - `get_port()` handles TCP, SCTP, UDP/UDPLite, ICMP, and ICMPv6 by using `skb_header_pointer()`.
  - `ip_set_get_ip4_port()` validates fragmentation semantics and returns protocol or encoded ICMP type/code.
  - `ip_set_get_ip6_port()` uses `ipv6_skip_exthdr()` and fragment checks before calling `get_port()`.
- Dependencies/integration:
  - Exported for `ipset` consumers such as `bitmap:port`.
  - IPv6 helper is gated by `IS_ENABLED(CONFIG_IP6_NF_IPTABLES)`.
- Risks/constraints:
  - Fragment handling is intentionally conservative; later fragments of TCP/UDP/SCTP/ICMP are rejected because port info is unavailable.
  - Caller must decide whether non-TCP/UDP protocols are meaningful; this helper can return ICMP encodings too.
- Study notes: this is pure packet parsing utility code. It matters for correctness under non-linear skb and fragmented traffic.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_gen.h`
- Purpose: large generic template implementing hash-based `ipset` variants, including storage, lookup, resize, GC, dump, and create-time setup.
- Important symbols:
  - Core storage: `struct hbucket`, `struct htable`, `struct htype`, region-lock helpers (`ahash_numof_locks`, `ahash_region`).
  - Hashing: `HKEY(...)` uses `jhash2` over fixed-sized element structs.
  - Runtime operations: `mtype_add()`, `mtype_del()`, `mtype_test()`, `mtype_resize()`, `mtype_flush()`, `mtype_destroy()`, `mtype_list()`, `mtype_head()`.
  - Concurrency helpers: `mtype_uref()` for dump pinning, `mtype_gc()`/`mtype_gc_do()` for deferred expiration, `mtype_cancel_gc()`.
  - Optional feature macros drive specialization: `IP_SET_HASH_WITH_NETS`, `..._NETMASK`, `..._BITMASK`, `..._MARKMASK`, `..._MULTI`, `IP_SET_EMIT_CREATE`.
- Dependencies/integration:
  - Requires per-type macros/functions for element equality, serialization, masking, parser entry points, and sometimes CIDR behavior.
  - Integrates with `ip_set_core` extensions and per-set locks; userspace writes are serialized by nfnetlink while readers use RCU.
- Risks/constraints:
  - Resize logic is complex and concurrency-heavy: old tables stay alive via `ref`/`uref` until readers/dumps/GC finish.
  - Bucket growth and region `maxelem` enforcement can return `-EAGAIN`, `-ERANGE`, or `-IPSET_ERR_HASH_FULL` depending on path.
  - Timeout GC and resize both mutate bucket topology, increasing bug surface for stale-pointer or ext-size accounting issues.
  - Hash keying assumes `HKEY_DATALEN` is a multiple of `u32`.
- Study notes: this header is the main implementation engine for all hash set types. Concrete `.c` files mostly define element shape and packet/netlink parsing; the hard behavior is here.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ip.c`
- Purpose: implements `hash:ip` for IPv4 and IPv6, with optional netmask/bitmask aggregation and extension support.
- Important symbols/configuration:
  - IPv4 element: `struct hash_ip4_elem { __be32 ip; }`; IPv6 element: `struct hash_ip6_elem { union nf_inet_addr ip; }`.
  - Equality/listing helpers: `hash_ip{4,6}_data_equal()`, `_data_list()`, `_data_next()`.
  - Packet paths: `hash_ip4_kadt()` masks IPv4 with `h->bitmask.ip`; `hash_ip6_kadt()` masks IPv6 via `nf_inet_addr_mask_inplace()`.
  - Userspace paths: IPv4 supports `IP_TO`/`CIDR` range expansion; IPv6 explicitly rejects ranges and only permits host CIDR (`128`).
  - Registration: `hash_ip_type`, revisions 0..6, `create_flags[rev_max] = IPSET_CREATE_FLAG_BUCKETSIZE`.
- Dependencies/integration:
  - Instantiates `ip_set_hash_gen.h` twice, once for IPv4 and once for IPv6, with `IP_SET_EMIT_CREATE` on the IPv6 inclusion so the generic `hash_ip_create` is emitted.
  - Uses both `IP_SET_HASH_WITH_NETMASK` and `IP_SET_HASH_WITH_BITMASK`, so create-time options may specify either but not both.
- Risks/constraints:
  - Zero-valued post-mask addresses are rejected as invalid elements.
  - IPv4 range add can chunk via `IPSET_MAX_RANGE` and `-ERANGE`/`h->next` retry behavior.
  - Behavior is aggregation-sensitive: bitmask or netmask changes what “same element” means.
- Study notes: this file is a clean example of how one set type reuses the generic hash engine for dual-stack variants with minimal custom code.

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipmac.c`
- Purpose: implements `hash:ip,mac` for IPv4 and IPv6, storing exact IP+Ethernet address tuples.
- Important symbols/configuration:
  - Element structs pair IP with MAC, padded through a `foo[2]` union so hashing/equality work over aligned fixed-size storage.
  - Equality/listing helpers compare both address families and MAC via `ether_addr_equal()`.
  - Packet paths require Ethernet skb context and choose source vs destination MAC by `IPSET_DIM_TWO_SRC`.
  - Userspace paths require both `IPSET_ATTR_IP` and `IPSET_ATTR_ETHER`; zero MAC is rejected.
  - Registration: `hash_ipmac_type`, revisions 0..1, with bucket-size/initval support.
- Dependencies/integration:
  - Uses the generic hash template for IPv4 and IPv6.
  - Unlike `hash:ip`, this type does not define netmask/bitmask features; elements are exact tuples.
- Risks/constraints:
  - Kernel-side operations are tied to Ethernet framing and can return `-EINVAL` on non-Ethernet traffic.
  - Exact-tuple semantics mean there is no incomplete-MAC fill behavior here; that behavior exists only in `bitmap:ip,mac`.
  - IPv6 variant’s `data_next()` is empty because ranged retry expansion is not used there.
- Study notes: compare this with `bitmap:ip,mac` to see two distinct design choices for IP+MAC matching: sparse exact hash tuples here vs dense range-backed entries with deferred MAC completion there.
