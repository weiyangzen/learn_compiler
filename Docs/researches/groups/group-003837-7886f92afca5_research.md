## `sources/bpf-next/include/net/netfilter/nf_flow_table.h`
Defines the core netfilter flow-table data model for software fastpath and hardware offload: `nf_flowtable`, `nf_flowtable_type`, `flow_offload`, tuple/hash wrappers, route descriptors, and hook/offload entry points. It depends on conntrack, flow dissector, dst, PPPoE, and per-net flow-table stats; notable inline logic includes callback registration under `flow_block_lock`, PPPoE inner-protocol parsing, jiffies-based timeout math, and many alignment/bitfield assumptions that are easy to misuse when extending tuple keys or offload state.

## `sources/bpf-next/include/net/netfilter/nf_hooks_lwtunnel.h`
A very small interface header that only exposes `nf_hooks_lwtunnel_sysctl_handler()` when `CONFIG_SYSCTL` is enabled. Its integration role is sysctl plumbing for netfilter/lwtunnel interaction; study it alongside the sysctl table definitions because this file itself contains no policy or storage.

## `sources/bpf-next/include/net/netfilter/nf_log.h`
Declares the netfilter logging backend API: `nf_logger`, `nf_loginfo`, logger registration/binding helpers, packet/trace logging entry points, and a small formatted log buffer helper. The main risk is union misuse in `nf_loginfo` and backend lifetime/reference mistakes around `nf_logger_find_get()` / `nf_logger_put()`, especially since behavior can vary per network namespace via `nf_log_set()` and `sysctl_nf_log_all_netns`.

## `sources/bpf-next/include/net/netfilter/nf_nat.h`
Defines the NAT core interface and per-conntrack NAT extension layout (`nf_conn_nat`), plus hook registration, packet manipulation, checksum adjustment, ICMP reply translation, and initialization status helpers. Important details are `HOOK2MANIP()` hook-to-direction mapping, config-dependent fields like `masq_index`, and `nf_nat_oif_changed()` only being meaningful for masquerade on `POST_ROUTING` original-direction traffic.

## `sources/bpf-next/include/net/netfilter/nf_nat_helper.h`
Declares helper APIs for application-level NAT payload rewriting and expected-connection tracking: TCP/UDP mangle helpers, `nf_nat_follow_master()`, and expected-port allocation. The main study point is that `nf_nat_mangle_tcp_packet()` is just the `adjust=true` wrapper, so sequence/checksum adjustment semantics live in the underlying implementation.

## `sources/bpf-next/include/net/netfilter/nf_nat_masquerade.h`
Provides the public entry points for IPv4/IPv6 masquerade and the notifier registration lifecycle used by inet-wide masquerade support. It sits on top of `nf_nat.h`; risks are mostly lifecycle-related, since notifier registration/unregistration must match global masquerade usage.

## `sources/bpf-next/include/net/netfilter/nf_nat_redirect.h`
Declares IPv4 and IPv6 redirect helpers that apply `nf_nat_range2` redirection at a given hook. This is a narrow API surface; the main integration question is which callers select redirect versus general NAT setup.

## `sources/bpf-next/include/net/netfilter/nf_queue.h`
Defines `nf_queue_entry`, queue handler callbacks, and queue-selection hashing helpers for IPv4/IPv6/bridge packets before sending packets to userspace. The hashing helpers intentionally normalize direction so both directions land in the same queue, but IPv6/bridge hashing is lossy and header access failures collapse to `0`, which is a collision/fairness risk to remember.

## `sources/bpf-next/include/net/netfilter/nf_reject.h`
Contains a single inline policy helper, `nf_reject_verify_csum()`, that tells reject code whether it makes sense to verify a transport checksum for a protocol. It explicitly declines checksum verification for protocols with optional, alternate, or partial integrity schemes, so callers must not treat `true` as “checksum already valid,” only as “verification is applicable.”

## `sources/bpf-next/include/net/netfilter/nf_socket.h`
A small declaration header for slow-path socket lookup helpers `nf_sk_lookup_slow_v4()` and `_v6()`. Its role is late socket association for skb/netfilter paths; actual lookup cost and policy live outside this header.

## `sources/bpf-next/include/net/netfilter/nf_synproxy.h`
Defines shared SYNPROXY per-net state (`synproxy_net`, per-cpu stats), parsed TCP option state, and the IPv4/IPv6 init/hook/send/receive helpers used to synthesize SYN-ACK cookies and validate ACKs. Integration is split by family and gated by `CONFIG_IPV6`, with stubbed no-op IPv6 init/fini when disabled; the main risks are per-net hook refcount handling and correctly pairing option parsing with cookie generation/validation.

## `sources/bpf-next/include/net/netfilter/nf_tables.h`
This is the central nftables kernel header: it defines packet context (`nft_pktinfo`), register/data model, verdicts, expressions, sets, chains, tables, objects, flowtables, tracing, per-net state, and the transaction/generation machinery for control-plane updates. It integrates tightly with netlink and flow offload, and the main study risks are the packed bitfields/alignment constraints, RCU plus generation-mask rules, byte-offset-based set extensions, and the fact that control-plane transaction state and datapath objects are intentionally interleaved in the same types.

## `sources/bpf-next/include/net/netfilter/nf_tables_core.h`
Declares the built-in nftables expression/object types, fast expression private layouts (`nft_bitwise_fast_expr`, `nft_cmp_fast_expr`, etc.), set backend types/lookups, and shared eval helpers used by the core interpreter and fast paths. The notable dependency is on `nf_tables.h`; fast structs here are effectively internal ABI between init/dump/eval code, and the retpoline-configured lookup declarations show that indirect-call mitigation affects how set lookup dispatch is arranged.

## `sources/bpf-next/include/net/netfilter/nf_tables_ipv4.h`
Provides inline helpers to populate and validate `nft_pktinfo` for IPv4 packets in regular and ingress contexts. The key study point is offset handling: validate helpers use `skb_header_pointer()` and compute absolute transport offsets, while ingress helpers work from already-pulled headers and update IPv4 stats on truncation or header errors.

## `sources/bpf-next/include/net/netfilter/nf_tables_ipv6.h`
The IPv6 analogue of the IPv4 helper header, using `ipv6_find_hdr()` to resolve transport protocol and fragment offset and falling back to `nft_set_pktinfo_unspec()` on parse failure. Its behavior is config-gated by `CONFIG_IPV6`, and malformed ingress packets increment IPv6 stats; the main risk is that transport-offset discovery can fail on extension-header complexity or oversize offsets.

## `sources/bpf-next/include/net/netfilter/nf_tables_offload.h`
Defines the nftables hardware-offload translation layer: offload register descriptors, dependency tracking, nftables-specific flow match/rule structures, and helpers/macros to build `flow_rule` matches and actions. It sits between nftables expressions and generic flow offload, and the biggest hazards are keeping `ctx->num_actions` within the target action array, understanding that this header has its own `nft_flow_key` schema separate from `nf_flow_table.h`, and correctly filling masks when using the convenience macros.

## `sources/bpf-next/include/net/netfilter/nf_tproxy.h`
Declares transparent-proxy helpers for socket lookup, TIME_WAIT handling, address selection, and skb socket assignment for IPv4/IPv6. The inline helpers are easy to get wrong: `nf_tproxy_sk_is_transparent()` consumes the socket ref on failure, `nf_tproxy_twsk_deschedule_put()` requires BH disabling, and `nf_tproxy_assign_sock()` transfers ownership into the skb/destructor path.

## `sources/bpf-next/include/net/netfilter/nft_fib.h`
Defines the private state and API for nftables FIB expressions, including fast-skip heuristics for loopback or already-routed local receive traffic and helpers to resolve l3mdev master ifindex. Integration is with nftables expression evaluation, and the main risk is over-assuming `nft_fib_can_skip()` applicability since it is intentionally limited to a small subset of hook points and socket states.

## `sources/bpf-next/include/net/netfilter/nft_meta.h`
Declares the nftables metadata expression layout and its init/dump/eval/destroy/validate operations for both get and set variants, plus inner-tunnel evaluation support. The key symbols are `struct nft_meta` and the `dreg`/`sreg` union; the main study risk is confusing read-style and write-style expressions because the same storage type serves both.

## `sources/bpf-next/include/net/netfilter/nft_reject.h`
Provides the nftables reject expression interface, including the small private `struct nft_reject`, netlink policy exposure, and family-specific ICMP/ICMPv6 code validators. Integration is straightforward with nftables expression parsing, and the main correctness point is matching reject type and code to the active protocol family.

## `sources/bpf-next/include/net/netfilter/xt_rateest.h`
Defines the shared xtables rate-estimator object with explicit cacheline placement comments to keep `bstats` and `lock` hot for the target path and `rate_est` colder for match-time reads. The main risks are RCU lifetime and refcount handling via `xt_rateest_lookup()` / `xt_rateest_put()`.

## `sources/bpf-next/include/net/netkit.h`
Declares the CONFIG_NETKIT-facing BPF attach/detach/query hooks and `netkit_peer_dev()` indirection, with stubbed `-EINVAL`/`NULL` fallbacks when the feature is disabled. Its integration role is feature gating: callers must be prepared for the entire API to be inert at build time.

## `sources/bpf-next/include/net/netlabel.h`
A large public API for NetLabel, covering management protocol constants, audit state, LSM security attribute/cache/category structures, CALIPSO ops registration, and many config-gated helpers for mapping, socket/skbuff labeling, and cache management. The main study risks are ownership encoded in `netlbl_lsm_secattr.flags`, the sparse linked-list category bitmap format, and the many `CONFIG_NETLABEL` stubs that silently turn operations into `-ENOSYS`, no-ops, or benign defaults.

## `sources/bpf-next/include/net/netlink.h`
This is the core netlink helper header for message and attribute parsing, validation, sizing, building, and typed access, plus the `nla_policy` validation DSL and strict/deprecated validation mode wrappers. It is foundational ABI/tooling code, and the biggest study points are the strict-vs-liberal parsing split, nested attribute flag enforcement, 64-bit padding/alignment helpers, and the overloaded `nla_policy` union fields that depend heavily on `.type` and `.validation_type`.

## `sources/bpf-next/include/net/netmem.h`
Defines the network-memory abstraction over normal pages and provider-backed `net_iov` objects, including the overlaid `netmem_desc`, tagged `netmem_ref`, conversion/refcount/DMA helpers, and layout `static_assert`s against `struct page`. This file is highly ABI-sensitive: it relies on exact field offsets in `struct page`, LSB pointer tagging for `NET_IOV`, and distinct lifetime semantics for page-backed versus provider-backed memory, so the unsafe conversion helpers are only valid when the backing type is already known.

## `sources/bpf-next/include/net/netns/bpf.h`
Holds per-network-namespace BPF attachment state: compiled run arrays, directly attached programs, and link lists indexed by `enum netns_bpf_attach_type`. The design is simple but index-coupled, so enum growth must stay synchronized with the fixed-size arrays.

## `sources/bpf-next/include/net/netns/can.h`
Defines per-netns CAN state including procfs entries, receive filter lists, stats timer data, and the CAN gateway job list. Integration is with CAN receive-path filtering and proc/sysctl exposure; the main study point is that this type only stores state, while locking and timer ownership semantics are external.

## `sources/bpf-next/include/net/netns/conntrack.h`
Collects per-netns conntrack protocol timeouts, sysctl knobs, stats, and notifier pointers, with config-gated protocol-specific substructures and flow-offload timeout knobs. Its integration role is central storage for conntrack behavior, and the main risk is assuming fields always exist since the struct shape depends heavily on protocol and feature configs.

## `sources/bpf-next/include/net/netns/core.h`
Stores a small set of core per-netns sysctls and related proc/RPS pointers. It is mostly a passive container; the only real study note is that availability of some fields depends on `CONFIG_PROC_FS`, `CONFIG_RPS`, and `CONFIG_SYSCTL`.

## `sources/bpf-next/include/net/netns/flow_table.h`
Defines per-netns flow-table statistics storage via `struct netns_ft` and `struct nf_flow_table_stat`. It exists to back the macros in `nf_flow_table.h`, so code using those macros implicitly depends on this per-cpu allocation being present.

## `sources/bpf-next/include/net/netns/generic.h`
Provides the generic per-netns private-data access model and the `net_generic()` helper that RCU-dereferences `net->gen` and returns the module-owned slot by id. The comments are the main contract: modules own allocation via pernet ops and must not retarget these pointers during a namespace lifetime.

## `sources/bpf-next/include/net/netns/hash.h`
A tiny helper exposing `net->hash_mix` through `net_hash_mix()`. Its role is just making namespace-specific hash seeding available to callers.

## `sources/bpf-next/include/net/netns/ieee802154_6lowpan.h`
Defines the per-netns 6LoWPAN fragment queue directory and optional sysctl header holder. It is a narrow storage header; meaningful behavior comes from `inet_frag` consumers elsewhere.

## `sources/bpf-next/include/net/netns/ipv4.h`
This is the large per-netns IPv4/TCP/UDP/routing/sysctl state container, with explicit cacheline grouping comments for hot tunables, routing tables, peer/fqdir pointers, and a very broad set of protocol knobs. It is performance-sensitive and concurrency-heavy storage rather than logic; study notes should focus on the cacheline annotations, config-dependent members, and the mixture of raw values, RCU pointers, atomics, and externally protected lists/tables.

## `sources/bpf-next/include/net/netns/ipv6.h`
The IPv6 counterpart to `netns/ipv4.h`, combining `dst_ops`, sysctl storage, fib6/routing structures, peers, fragmentation state, multicast, notifier ops, and optional segment-routing/IOAM state. The main risk is complexity of ownership and synchronization across RCU, spinlocks, rwlocks, timers, and work items, plus a struct layout that intentionally begins with `ip6_dst_ops`.

## `sources/bpf-next/include/net/netns/mctp.h`
Defines per-netns MCTP route lists, bound-socket hash tables, tag/key allocation state, default network id, and neighbor list storage. The `mctp_bind_hash()` helper shows how `(type, src_eid, dest_eid)` drives lookup; concurrency is split across RTNL, mutexes, spinlocks, and RCU, so lifetime rules matter more than the storage itself.

## `sources/bpf-next/include/net/netns/mib.h`
Provides per-netns SNMP/MIB statistic holders through `DEFINE_SNMP_STAT` macros for IPv4/IPv6/TCP/UDP/ICMP/XFRM/TLS/MPTCP as enabled by config. This is pure stats storage, with the main study point being conditional struct shape changes across configs.

## `sources/bpf-next/include/net/netns/mpls.h`
Stores per-netns MPLS settings and the platform-label table, protected by a mutex plus `seqcount_mutex_t` and exposed through a sysctl header. The interesting integration detail is the RCU pointer-to-pointer label table combined with sequence-counted mutation.

## `sources/bpf-next/include/net/netns/netfilter.h`
Defines per-netns netfilter state: proc/sysctl headers, registered loggers, per-family hook arrays, and defragmentation user counts. It is the namespace anchor for hook dispatch, and the key study note is the widespread use of `__rcu` hook arrays whose exact shape depends on enabled netfilter families.

## `sources/bpf-next/include/net/netns/nexthop.h`
Holds per-netns nexthop objects indexed by RB-tree and device hash, plus an allocation sequence/id counter and blocking notifier chain. The comments indicate `seq` is protected by `rtnl_mutex`, so lock discipline matters if callers extend this state.

## `sources/bpf-next/include/net/netns/nftables.h`
A tiny per-netns nftables state holder with `base_seq` and `gencursor`. It integrates directly with the generation-mask helpers in `nf_tables.h`, so even this small struct is on the correctness path for rule activation/deactivation.

## `sources/bpf-next/include/net/netns/packet.h`
Stores the per-netns AF_PACKET socket list and its mutex. It is simple infrastructure state with no inline behavior.

## `sources/bpf-next/include/net/netns/sctp.h`
Defines the very large per-netns SCTP state block: stats, proc/sysctl entries, control/tunnel sockets, address lists and timers, locking, and many protocol tunables documented inline. The main study value is in those comments because they encode protocol meaning; risks come from many mutable lists with separate locks and the large number of per-net behavioral switches.

## `sources/bpf-next/include/net/netns/smc.h`
Stores per-netns SMC statistics, fallback-reason state, handshake constraint flags, sysctl values, and optional handshake-control BPF state. Integration is mixed mutex/RCU/config-gated storage, with the main risk being feature-dependent semantics rather than data layout complexity.

## `sources/bpf-next/include/net/netns/unix.h`
Defines per-netns UNIX-domain socket table storage and the `sysctl_max_dgram_qlen` knob. It is a small container; synchronization is via table spinlocks plus the external sysctl/control paths.

## `sources/bpf-next/include/net/netns/vsock.h`
Stores per-netns vsock port allocation state and network-mode policy (`GLOBAL` vs `LOCAL`), including child-namespace mode and locking policy flags. The notable study point is that `port` is protected by an external lock in `af_vsock.c`, not by anything in this struct.

## `sources/bpf-next/include/net/netns/xdp.h`
Defines a minimal per-netns XDP object list protected by a mutex. This is just namespace anchoring for XDP state registration.

## `sources/bpf-next/include/net/netns/xfrm.h`
The main per-netns XFRM/IPsec storage header, covering state and policy hashes, caches, notifier sockets, sysctls, dst ops, hash-generation seqcounts, config mutexes, and NAT keepalive work. It is heavily concurrency-sensitive and mixes RCU, spinlocks, seqcount+spinlock, mutexes, and workqueues, so extension work needs a clear map of which tables are lookup-hot and which mutations are serialized.

## `sources/bpf-next/include/net/netprio_cgroup.h`
Provides small helpers for cgroup-based socket network priority tagging when `CONFIG_CGROUP_NET_PRIO` is enabled, with zero/no-op fallbacks otherwise. The key behavior is that `sock_update_netprioidx()` intentionally skips interrupt context, and `task_netprioidx()` relies on RCU-protected `task_css()` lookup.
