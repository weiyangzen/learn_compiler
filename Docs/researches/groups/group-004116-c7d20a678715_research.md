## `sources/bpf-next/net/netfilter/xt_connmark.c`
- Purpose: Xtables `CONNMARK` target plus `connmark` match. It copies/updates marks between `skb->mark` and conntrack `ct->mark`, with optional bit shifting in revision 2.
- Key symbols: `connmark_tg_shift()` implements `XT_CONNMARK_SET`, `SAVE`, `RESTORE`; `connmark_mt()` matches `ct->mark & mask`; `connmark_tg_reg[]` exposes IPv4/IPv6 rev1/rev2 targets; `connmark_mt_reg` exposes the match.
- Dependencies/integration: relies on conntrack lookup via `nf_ct_get()`, netns refcounting via `nf_ct_netns_get/put()`, and event propagation via `nf_conntrack_event_cache(IPCT_MARK, ct)`.
- Risks/study notes: no effect without an attached conntrack entry; mark updates use `READ_ONCE/WRITE_ONCE` but no explicit locking, so this is optimized for atomic field replacement rather than compound coordination; rev1 target is just a compatibility wrapper into rev2-without-shift behavior.

## `sources/bpf-next/net/netfilter/xt_conntrack.c`
- Purpose: `conntrack` match, a broad conntrack-aware predicate covering state, status, direction, L3/L4 addresses and ports, and expiry windows.
- Key symbols: `conntrack_mt()` is the common evaluator; `ct_proto_port_check()` and `_v3()` handle exact vs ranged ports; helper wrappers `conntrack_mt_v1/v2/v3` bind ABI revisions to `xt_conntrack_mtinfo{1,2,3}`.
- Dependencies/integration: uses `nf_ct_get()`, tuple data from `ct->tuplehash`, `nf_ct_protonum()`, conntrack status bits, and xtables revisioned registration in `conntrack_mt_reg[]`.
- Risks/study notes: boolean expressions heavily use XOR-with-invert idioms and are easy to misread; behavior for untracked/invalid packets is special-cased before deeper field checks; revision 3 adds port ranges, so ABI study should compare userspace struct layouts, not just logic.

## `sources/bpf-next/net/netfilter/xt_cpu.c`
- Purpose: simple `cpu` match that tests the current processing CPU.
- Key symbols: `cpu_mt()` compares `info->cpu` to `smp_processor_id()` with optional inversion; `cpu_mt_check()` only validates that `invert` is 0/1.
- Dependencies/integration: no protocol-specific parsing; registers a single `NFPROTO_UNSPEC` match.
- Risks/study notes: semantics depend on runtime packet steering/IRQ affinity, so matching is environmental rather than packet-intrinsic.

## `sources/bpf-next/net/netfilter/xt_dccp.c`
- Purpose: `dccp` match for DCCP source/destination port ranges, packet types, and option presence.
- Key symbols: `dccp_find_option()` walks variable-length DCCP options using a global scratch buffer `dccp_optbuf` protected by `dccp_buflock`; `dccp_mt()` combines checks through `DCCHECK`.
- Dependencies/integration: parses `struct dccp_hdr` from skb payload; registers IPv4/IPv6 matches locked to `IPPROTO_DCCP`.
- Risks/study notes: module emits a one-time deprecation warning for removal in 2027; malformed/truncated headers set `hotdrop`; global option buffer plus spinlock is a notable legacy design choice.

## `sources/bpf-next/net/netfilter/xt_devgroup.c`
- Purpose: `devgroup` match against ingress/egress netdevice group IDs.
- Key symbols: `devgroup_mt()` tests `xt_in(par)->group` and `xt_out(par)->group` with masks and per-direction inversion; `devgroup_mt_check_hooks()` restricts where source vs destination matching is legal.
- Dependencies/integration: depends on interface metadata rather than packet headers; one `NFPROTO_UNSPEC` match.
- Risks/study notes: hook validation is important because `xt_in()`/`xt_out()` are not meaningful in all chains; match flags are minimal and explicitly validated.

## `sources/bpf-next/net/netfilter/xt_dscp.c`
- Purpose: two related matches: `dscp` for DSCP field equality and `tos` revision 1 for masked TOS/traffic-class matching.
- Key symbols: `dscp_mt()` / `dscp_mt6()` extract DSCP by right-shifting `ipv4_get_dsfield()` / `ipv6_get_dsfield()`; `tos_mt()` applies mask/value matching for both families.
- Dependencies/integration: uses `xt_dscp_info` and `xt_tos_match_info`; registers four matches total.
- Risks/study notes: only `dscp` has an explicit range validator (`XT_DSCP_MAX`); `tos` trusts struct contents and masks directly.

## `sources/bpf-next/net/netfilter/xt_ecn.c`
- Purpose: `ecn` match for IP ECN bits and TCP ECE/CWR flags.
- Key symbols: `match_tcp()` parses TCP header flags; `match_ip()` and `match_ipv6()` extract ECN bits from IPv4 TOS / IPv6 flow label; `ecn_mt4/6()` compose these checks.
- Dependencies/integration: IPv4/IPv6 have separate `checkentry` functions because they inspect `ipt_ip` / `ip6t_ip6` rule metadata to ensure TCP-only flag matching.
- Risks/study notes: validator rejects unsupported `operation`/`invert` bits and prevents matching TCP flags on non-TCP rules; TCP parsing failure does not hotdrop, unlike some other matches.

## `sources/bpf-next/net/netfilter/xt_esp.c`
- Purpose: `esp` match for IPsec ESP SPI ranges.
- Key symbols: `spi_match()` compares `ntohl(eh->spi)` against configured min/max and inversion; `esp_mt()` rejects fragments and marks tiny/truncated packets as `hotdrop`.
- Dependencies/integration: protocol-locked to `IPPROTO_ESP` for IPv4 and IPv6.
- Risks/study notes: narrow, header-only parser; correctness hinges on transport header offset being valid from xtables core.

## `sources/bpf-next/net/netfilter/xt_hashlimit.c`
- Purpose: per-key rate limiting match (`hashlimit`) with revisioned ABI, per-netns tables, `/proc` visibility, IPv4/IPv6 keying, packet-count or byte-count modes, and newer rate-match windowing.
- Key symbols: `xt_hashlimit_htable` stores config, proc entry, delayed GC work, and hash buckets of `dsthash_ent`; `hashlimit_mt_common()` is the runtime evaluator; `cfg_copy()` normalizes rev1/2/3 config into `hashlimit_cfg3`; `/proc` readers use `dl_seq_ops*`.
- Dependencies/integration: uses jhash, RCU, delayed work, procfs, pernet ops, xtables `usersize` ABI trimming, and packet tuple extraction through `hashlimit_init_dst()`. IPv6 support is conditional on `CONFIG_IP6_NF_IPTABLES`.
- Risks/study notes: this is the most stateful file in the set. Important edge cases include races on entry creation (`race` path), saturation/overflow checks in `user2credits*()`, and behavior differences between classic token-bucket limiting and rev3 `XT_HASHLIMIT_RATE_MATCH`. `/proc` show paths recalc live counters under locks, so they are introspection, not static snapshots.

## `sources/bpf-next/net/netfilter/xt_helper.c`
- Purpose: `helper` match for related connections based on the conntrack helper attached to the master connection.
- Key symbols: `helper_mt()` walks `ct -> master -> nf_conn_help -> helper`; empty `info->name` matches any helper, otherwise it compares against `helper->name`.
- Dependencies/integration: depends on conntrack and conntrack helper infrastructure, with netns reference acquisition in `helper_mt_check()`.
- Risks/study notes: matching only applies to packets with a conntrack entry that is itself related to a master flow; the string compare uses `strncmp(..., strlen(helper->name))`, so studying exact userspace semantics around prefixes is worthwhile.

## `sources/bpf-next/net/netfilter/xt_hl.c`
- Purpose: two small matches: IPv4 `ttl` and IPv6 `hl` (hop limit) comparisons.
- Key symbols: `ttl_mt()` and `hl_mt6()` implement EQ/NE/LT/GT modes; `ttl_mt_check()` and `hl_mt6_check()` validate enum-like mode ranges.
- Dependencies/integration: separate registrations for IPv4 `ttl` and IPv6 `hl`.
- Risks/study notes: behavior is straightforward; invalid mode falls through to `false` even after check-time validation.

## `sources/bpf-next/net/netfilter/xt_ipcomp.c`
- Purpose: `ipcomp` match for IPsec IPComp CPI/SPI-like identifier ranges.
- Key symbols: `comp_mt()` parallels `xt_esp.c`, reading `struct ip_comp_hdr` and checking `cpi`; `comp_mt_check()` validates inversion flags.
- Dependencies/integration: protocol-locked to `IPPROTO_COMP` for IPv4 and IPv6.
- Risks/study notes: nearly identical structure to `xt_esp.c`; malformed or truncated header triggers `hotdrop`.

## `sources/bpf-next/net/netfilter/xt_iprange.c`
- Purpose: `iprange` match for arbitrary source/destination IPv4 or IPv6 ranges.
- Key symbols: `iprange_mt4()` uses host-order comparisons on `saddr/daddr`; `iprange_ipv6_lt()` provides lexicographic IPv6 ordering; `iprange_mt6()` applies the same min/max logic to IPv6.
- Dependencies/integration: `xt_iprange_mtinfo` supplies min/max unions and flag bits.
- Risks/study notes: there is no explicit `checkentry`; correctness assumes userspace provides coherent min/max ranges and flags. Debug logs are the only visibility on mismatches.

## `sources/bpf-next/net/netfilter/xt_ipvs.c`
- Purpose: `ipvs` match over IPVS-managed packets and connection properties.
- Key symbols: `ipvs_mt()` can match bare `skb->ipvs_property`, L4 protocol, virtual port, controlling connection port, conntrack direction, forwarding method, and virtual address. It retrieves an `ip_vs_conn` via protocol-specific `conn_out_get`.
- Dependencies/integration: combines xtables, IPVS core (`net_ipvs`, `ip_vs_fill_iph_skb`, `ip_vs_proto_get`), and conntrack for direction checks.
- Risks/study notes: only meaningful on packets already marked as IPVS property; family validation happens in `ipvs_mt_check()`. The `__ip_vs_conn_put(cp)` path is mandatory and is handled correctly.

## `sources/bpf-next/net/netfilter/xt_l2tp.c`
- Purpose: `l2tp` match for L2TPv2/L2TPv3 control/data packets, over UDP or direct IP encapsulation.
- Key symbols: `l2tp_udp_mt()` and `l2tp_ip_mt()` parse differing wire layouts into a normalized `struct l2tp_data`; `l2tp_match()` then checks type/version/TID/SID depending on protocol version and packet kind.
- Dependencies/integration: inspects IPv4 rule proto via `ipt_entry`, IPv6 via `ip6t_entry`; IPv6 runtime parsing uses `ipv6_find_hdr()`.
- Risks/study notes: validation is nontrivial: at least one meaningful selector must be present, version 2 forbids IP encapsulation, and v2 TID/SID must fit 16 bits. Good file for ABI study because match behavior depends heavily on flag combinations.

## `sources/bpf-next/net/netfilter/xt_length.c`
- Purpose: `length` match for packet size ranges.
- Key symbols: IPv4 uses `skb_ip_totlen(skb)` in `length_mt()`, IPv6 uses raw `skb->len` in `length_mt6()`.
- Dependencies/integration: one simple match per family using `xt_length_info`.
- Risks/study notes: IPv4 and IPv6 length sources differ, so semantics are not perfectly symmetric.

## `sources/bpf-next/net/netfilter/xt_limit.c`
- Purpose: global token-bucket rate limiter (`limit`) shared across all packets hitting a rule.
- Key symbols: `xt_limit_priv` stores mutable `prev` and `credit`; `limit_mt()` updates credits locklessly with `xchg` and `cmpxchg`; `user2credits()` converts userspace rate scale to internal credits.
- Dependencies/integration: `limit_mt_check()` allocates shared per-rule state and stores it through `r->master`; compat translation helpers preserve 32-bit userspace ABI.
- Risks/study notes: this is SMP-aware but intentionally single-state per rule, not per-flow; the lockless update loop is subtle and worth close reading. `usersize = offsetof(..., prev)` keeps kernel-only state out of userspace ABI.

## `sources/bpf-next/net/netfilter/xt_mac.c`
- Purpose: `mac` match on Ethernet source MAC.
- Key symbols: `mac_mt()` requires an Ethernet device, a set MAC header of at least `ETH_HLEN`, then compares `eth_hdr(skb)->h_source`.
- Dependencies/integration: only valid in ingress-ish hooks (`PRE_ROUTING`, `LOCAL_IN`, `FORWARD`) for IPv4 and IPv6.
- Risks/study notes: does not apply to non-Ethernet devices or packets with missing L2 header context.

## `sources/bpf-next/net/netfilter/xt_mark.c`
- Purpose: packet mark support: `MARK` target updates `skb->mark`; `mark` match tests it.
- Key symbols: `mark_tg()` computes `(old & ~mask) ^ mark`; `mark_mt()` matches masked equality with invert. Target is revision 2 only.
- Dependencies/integration: target is exposed for IPv4, optionally ARP, and optionally IPv6; match is `NFPROTO_UNSPEC`.
- Risks/study notes: simple but ABI-relevant because target/match names differ by case and aliasing; ARP support is compile-time conditional.

## `sources/bpf-next/net/netfilter/xt_multiport.c`
- Purpose: `multiport` match for small sets/ranges of TCP/UDP/UDPLite/SCTP/DCCP ports.
- Key symbols: `ports_match_v1()` handles exact ports and encoded ranges using `pflags[]`; `multiport_valid_ranges()` validates the range encoding; `check()` constrains supported protocols and flags.
- Dependencies/integration: IPv4/IPv6 checkentry reads protocol from base rule metadata (`ipt_ip` / `ip6t_ip6`), then runtime parsing just grabs first two port fields from transport header.
- Risks/study notes: rule encoding is compact but tricky: a range consumes two entries and only the first has `pflags[i]` set. Fragmented or truncated packets hotdrop or fail.

## `sources/bpf-next/net/netfilter/xt_nat.c`
- Purpose: legacy xtables `SNAT`/`DNAT` targets for revisions 0, 1, and 2, adapting old range structs into `nf_nat_setup_info()`.
- Key symbols: `xt_nat_convert_range()` maps old `nf_nat_ipv4_range` into `nf_nat_range2`; target handlers `xt_snat_target_v{0,1,2}` / `xt_dnat_target_v{0,1,2}` differ only by input ABI and manipulation direction.
- Dependencies/integration: requires conntrack via `nf_ct_netns_get/put()` and NAT core `nf_nat_setup_info()`. Hook/table constraints are encoded in `xt_nat_target_reg[]`.
- Risks/study notes: revision 0 explicitly rejects `rangesize != 1`; runtime asserts expected conntrack state via `WARN_ON`, so incorrect core integration would be visible but not gracefully handled.

## `sources/bpf-next/net/netfilter/xt_nfacct.c`
- Purpose: `nfacct` match that updates an nfnetlink accounting object and returns whether it is over quota.
- Key symbols: `nfacct_mt()` calls `nfnl_acct_update()` then `nfnl_acct_overquota()`; `nfacct_mt_checkentry()` resolves the named accounting object and stores the kernel pointer.
- Dependencies/integration: tied to nfnetlink accounting infrastructure; two registered revisions with different struct sizes/usersizes.
- Risks/study notes: runtime side effect happens even when the match result is false, because counters are updated before quota check.

## `sources/bpf-next/net/netfilter/xt_osf.c`
- Purpose: IPv4/TCP `osf` match delegating to passive OS fingerprinting.
- Key symbols: `xt_osf_match_packet()` just rejects fragments and forwards everything to `nf_osf_match(...)` with `nf_osf_fingers`.
- Dependencies/integration: depends almost entirely on external OSF code/data; registered only for IPv4 TCP and limited hooks.
- Risks/study notes: this file is just the xtables shim; most behavior lives elsewhere, so study requires the OSF engine and fingerprint store not shown here.

## `sources/bpf-next/net/netfilter/xt_owner.c`
- Purpose: `owner` match for locally generated traffic, based on socket existence and socket file credentials.
- Key symbols: `owner_check()` validates match bits and userns-consistent UID/GID ranges; `owner_mt()` looks up `skb` socket, enforces netns match, then checks `fsuid`, `fsgid`, and optionally supplementary groups.
- Dependencies/integration: only registered on `LOCAL_OUT` and `POST_ROUTING` for IPv4/IPv6; relies on `skb_to_full_sk()`, `sock_net()`, and RCU-safe access to `sock->file->f_cred`.
- Risks/study notes: semantics around missing sockets are inverted carefully: absence can still satisfy rules like `! --socket-exists`. User namespace validation is a key safety gate.

## `sources/bpf-next/net/netfilter/xt_physdev.c`
- Purpose: `physdev` match for bridge physical in/out interfaces and bridged-traffic predicates.
- Key symbols: `physdev_mt()` inspects `nf_bridge` metadata, physical device names, and `XT_PHYSDEV_OP_*` bitmasks; `physdev_mt_check_hooks()` prevents unsupported `--physdev-out` use in `LOCAL_OUT` unless truly bridged.
- Dependencies/integration: bridge/netfilter integration through `nf_bridge_info_exists()`, `nf_bridge_get_physindev()`, and `nf_bridge_get_physoutdev()`.
- Risks/study notes: if bridge metadata does not exist, the function resolves by invert logic rather than hard failure. `physdev_mt_check()` may autoload `br_netfilter` once with `request_module("br_netfilter")`.

## `sources/bpf-next/net/netfilter/xt_pkttype.c`
- Purpose: `pkttype` match over L2 packet type.
- Key symbols: `pkttype_mt()` normally uses `skb->pkt_type`, but remaps `PACKET_LOOPBACK` into multicast/broadcast heuristically based on L3 destination and family.
- Dependencies/integration: family-agnostic registration.
- Risks/study notes: loopback special-casing means behavior is not a direct exposure of `skb->pkt_type`.

## `sources/bpf-next/net/netfilter/xt_policy.c`
- Purpose: `policy` match for IPsec/XFRM policy stacks on inbound or outbound packets.
- Key symbols: `match_xfrm_state()` checks addresses, proto, mode, SPI, reqid with per-field invert bits; `match_policy_in()` walks `skb_sec_path()` from inner to outer; `match_policy_out()` walks `skb_dst()->xfrm` chain.
- Dependencies/integration: tightly coupled to XFRM state structures and xtables `xt_policy_info` layout.
- Risks/study notes: return values are tri-state-ish (`-1` means “no policy context”), then remapped by `XT_POLICY_MATCH_NONE`; hook validation is essential because inbound and outbound policy views only exist on appropriate chains.

## `sources/bpf-next/net/netfilter/xt_quota.c`
- Purpose: `quota` match that decrements a byte quota until exhausted.
- Key symbols: `xt_quota_priv` holds mutable `quota` under `spinlock_t`; `quota_mt()` subtracts `skb->len` when possible and otherwise clamps quota to zero forever.
- Dependencies/integration: per-rule private state is allocated in `quota_mt_check()` and hidden from userspace via `usersize`.
- Risks/study notes: quota is global per rule, not per source/destination; once under quota threshold, even tiny packets stop matching because the counter is forced to zero.

## `sources/bpf-next/net/netfilter/xt_rateest.c`
- Purpose: `rateest` match comparing packet/byte rates from one or two estimator objects.
- Key symbols: `xt_rateest_mt()` reads `gnet_stats_rate_est64`, computes optional deltas, then compares using `LT/GT/EQ`; `xt_rateest_mt_checkentry()` validates mode/flag combinations and resolves named estimators.
- Dependencies/integration: uses external xt_rateest estimator registry (`xt_rateest_lookup/put`) plus generic net stats estimator reads.
- Risks/study notes: supports absolute comparison against constants or relative comparison against a second estimator; name length and estimator existence are enforced at rule load time.

## `sources/bpf-next/net/netfilter/xt_realm.c`
- Purpose: IPv4 `realm` match against routing realm (`dst->tclassid`) masked value.
- Key symbols: `realm_mt()` compares `info->id` with `dst->tclassid & info->mask`, plus inversion.
- Dependencies/integration: routing-destination metadata via `skb_dst(skb)`; IPv4-only registration with restricted hooks.
- Risks/study notes: no `checkentry`; assumes `skb_dst()` is valid in supported hooks.

## `sources/bpf-next/net/netfilter/xt_recent.c`
- Purpose: stateful `recent` match tracking recently seen IPs, hit timestamps, optional TTL matching, per-netns named tables, and `/proc/net/xt_recent/*` management.
- Key symbols: `recent_table` owns per-name state; `recent_entry` stores masked address, TTL, and a ring of timestamps; `recent_mt()` implements `SET`, `REMOVE`, `CHECK`, `UPDATE`, `REAP`; procfs handlers expose and mutate tables.
- Dependencies/integration: uses pernet ops, procfs, jhash-based bucket lookup, global `recent_lock`/`recent_mutex`, and IPv4/IPv6 address extraction with optional mask application via `nf_inet_addr_mask()`.
- Risks/study notes: this is another heavily stateful file. Watch the validation rules in `recent_mt_check()`: exactly one base operation bit must be set, `REAP` requires `seconds`, `hit_count` is capped, and rev0 is converted to rev1 with an all-ones default mask for compatibility. TTL handling changes for forwarded packets by incrementing TTL/hop-limit in some cases.

## `sources/bpf-next/net/netfilter/xt_repldata.h`
- Purpose: macro helper for allocating and initializing an initial xtables table object with a flexible array of standard entries followed by an aligned terminal error entry.
- Key symbols: `xt_alloc_initial_table(type, typ2)` computes hook count from `info->valid_hooks`, allocates a C99-compliant layout, fills `hook_entry[]`, `underflow[]`, standard rules with `NF_ACCEPT`, and appends `typ2##_ERROR_INIT`.
- Dependencies/integration: assumes caller scope provides `info`; relies on type-specific `*_replace`, `*_standard`, `*_error`, and initializer macros.
- Risks/study notes: “quantum tunneling in structs” comment is literal: the macro emulates a nonstandard trailing-object layout while keeping the source C99-compliant. ABI/layout-sensitive code should verify alignment math around `term_offset`.

## `sources/bpf-next/net/netfilter/xt_sctp.c`
- Purpose: `sctp` match for SCTP source/destination ports and chunk-type/flag predicates.
- Key symbols: `match_packet()` iterates SCTP chunks and supports `SCTP_CHUNK_MATCH_ALL`, `ANY`, and `ONLY`; `match_flags()` applies per-chunk flag masks; `sctp_mt()` combines these with `SCCHECK`.
- Dependencies/integration: protocol-locked to `IPPROTO_SCTP` for IPv4/IPv6; runtime chunk parsing reads directly from skb payload.
- Risks/study notes: malformed chunk headers set `hotdrop`; `chunkmap` semantics are subtle, especially `ALL` mode, which clears bits in a local copy until all requested chunk types have been seen.

## `sources/bpf-next/net/netfilter/xt_set.c`
- Purpose: xtables bridge to ipset, implementing `set` match revisions 0/1/3/4 and `SET` target revisions 0/1/2/3.
- Key symbols: `match_set()` wraps `ip_set_test()` and inversion; `ADT_OPT(...)` builds `ip_set_adt_opt`; revisioned match/target handlers mostly differ in struct ABI and optional support for return-nomatch, counters, timeouts, and packet metadata mapping.
- Dependencies/integration: deeply tied to ipset kernel API (`ip_set_nfnl_get_byindex`, `ip_set_add/del/test`, command flags). `set_target_v3()` can map set extensions into `skb->mark`, `skb->priority`, or TX queue.
- Risks/study notes: many revisions exist for compatibility, so ABI study matters as much as logic. Hook/table restrictions are only enforced for `--map-set` in rev3 target. Reference acquisition and release for each referenced set index are explicit and easy to audit.

## `sources/bpf-next/net/netfilter/xt_socket.c`
- Purpose: `socket` match used by transparent proxy setups to detect whether a packet corresponds to a local socket, optionally requiring transparent sockets and optionally restoring socket marks.
- Key symbols: `socket_match()` for IPv4 and `socket_mt6_v1_v2_v3()` for IPv6 perform slow socket lookup when `skb->sk` is absent, reject wildcard listeners unless configured otherwise, and optionally copy `sk->sk_mark` into `skb->mark`.
- Dependencies/integration: relies on `nf_sk_lookup_slow_v4/v6`, defragmentation helpers `nf_defrag_ipv4_enable/disable` and `nf_defrag_ipv6_enable/disable`, and revision-specific flag validators.
- Risks/study notes: revisions mainly widen allowed flags. Defragmentation enable/disable is an important side effect of loading rules. IPv4 revision 0 has implicit default flags via a static local info struct.

## `sources/bpf-next/net/netfilter/xt_state.c`
- Purpose: legacy `state` match exposing a subset of conntrack state.
- Key symbols: `state_mt()` maps conntrack presence/status into `XT_STATE_*` bits; `state_mt_check()` acquires conntrack netns refs.
- Dependencies/integration: thin wrapper over `nf_ct_get()` and conntrack state macros.
- Risks/study notes: effectively older/narrower than `xt_conntrack.c`; only checks state bits, not status/address/port metadata.

## `sources/bpf-next/net/netfilter/xt_statistic.c`
- Purpose: `statistic` match supporting random probability and every-Nth packet selection.
- Key symbols: `xt_statistic_priv` stores an atomic counter; `statistic_mt()` uses `get_random_u32()` in random mode and atomic compare/exchange in nth mode.
- Dependencies/integration: per-rule private state allocated in `statistic_mt_check()`, hidden from userspace with `usersize`.
- Risks/study notes: nth mode mutates shared global rule state, so matches are cross-CPU/global rather than flow-local.

## `sources/bpf-next/net/netfilter/xt_string.c`
- Purpose: `string` match backed by the kernel textsearch API.
- Key symbols: `string_mt()` calls `skb_find_text()` between configured offsets; `string_mt_check()` validates offsets/algorithm name/pattern length/flags then builds `ts_config` with `textsearch_prepare()`.
- Dependencies/integration: generic textsearch engine, possibly with autoload and ignore-case flags.
- Risks/study notes: check-time validation is strict and stores a kernel-only `config` pointer beyond `usersize`; runtime matching is pure lookup with invert handling.

## `sources/bpf-next/net/netfilter/xt_tcpmss.c`
- Purpose: `tcpmss` match for TCP Maximum Segment Size option ranges.
- Key symbols: `tcpmss_mt()` parses TCP options manually, searching for `TCPOPT_MSS` and validating `TCPOLEN_MSS`.
- Dependencies/integration: protocol-locked to TCP for IPv4/IPv6.
- Risks/study notes: absence of an MSS option returns `info->invert`; malformed or truncated TCP/options hotdrop. Useful to compare with generic TCP option walker patterns in `xt_tcpudp.c`.

## `sources/bpf-next/net/netfilter/xt_tcpudp.c`
- Purpose: core transport/header matches for `tcp`, `udp`, `udplite`, `icmp`, and `icmp6`.
- Key symbols: `tcp_mt()` checks ports, flags, and optional TCP option presence; `udp_mt()` checks ports; `icmp_match()` / `icmp6_match()` check type/code ranges. Shared helpers include `port_match()`, `tcp_find_option()`, and type/code predicates.
- Dependencies/integration: IPv4/IPv6 checkentry functions validate inversion flags and, for transport protocols, base-rule metadata already constrains `-p`.
- Risks/study notes: TCP fragment handling is intentionally harsh: `fragoff == 1` is hotdropped as suspicious. This file is foundational because many other matches assume transport header access patterns similar to these.

## `sources/bpf-next/net/netfilter/xt_time.c`
- Purpose: `time` match for date ranges, weekday masks, monthday masks, and daytime windows, optionally in local timezone and with contiguous overnight windows.
- Key symbols: `localtime_1/2/3()` reconstruct human-readable time components from seconds since epoch; `time_mt()` applies date/daytime/weekday/monthday filters in order; `time_mt_check()` validates flags and daytime values.
- Dependencies/integration: uses `ktime_get_real_seconds()` and the global kernel timezone `sys_tz`.
- Risks/study notes: comments explicitly reject using skb timestamps because of clock-type and qdisc side effects. The hardcoded `days_since_epoch[]` table only spans 1970-2039 in this implementation, despite 32-bit userspace date fields allowing later timestamps.

## `sources/bpf-next/net/netfilter/xt_u32.c`
- Purpose: `u32` match for a mini expression language over packet bytes.
- Key symbols: `u32_match_it()` executes each `xt_u32_test`: read a 32-bit word, apply chained `AND`, shifts, and `AT` indirections, then test against one or more min/max ranges. `u32_mt()` XORs result with `invert`.
- Dependencies/integration: works on raw skb bytes using `skb_copy_bits()`; checkentry only validates test-count bounds.
- Risks/study notes: packet offsets and arithmetic overflow checks are crucial, especially around `AT` indirection. This is expressive but easy to misuse because there is little semantic validation beyond array bounds.

## `sources/bpf-next/net/netlabel/Kconfig`
- Purpose: declares `CONFIG_NETLABEL`, gating the NetLabel subsystem behind `SECURITY`.
- Key symbols/config: `select CRC_CCITT if IPV6`; help text describes explicit packet labeling protocols like CIPSO/RIPSO and points to external tooling.
- Dependencies/integration: subsystem is optional and defaults to `n`.
- Risks/study notes: IPv6 support implicitly pulls `CRC_CCITT`; no other policy is visible here.

## `sources/bpf-next/net/netlabel/Makefile`
- Purpose: build graph for the NetLabel subsystem.
- Key symbols/config: always-built objects include `netlabel_user.o`, `netlabel_kapi.o`, domain hash/address list/mgmt/unlabeled/CIPSOv4; `netlabel_calipso.o` is conditionally built when IPv6 is enabled (`obj-$(subst m,y,$(CONFIG_IPV6))`).
- Dependencies/integration: `CONFIG_NETLABEL` Kconfig selection controls entering this directory; IPv6 object selection is forced to built-in style via `subst m,y,...`.
- Risks/study notes: the CALIPSO object’s condition is on `CONFIG_IPV6`, not a separate NetLabel option, so IPv6 capability affects binary composition directly.

## `sources/bpf-next/net/netlabel/netlabel_addrlist.c`
- Purpose: implementation of ordered IPv4/IPv6 address lists used by NetLabel mappings, plus audit-format helpers.
- Key symbols: search APIs `netlbl_af4list_search[_exact]()` and `netlbl_af6list_search[_exact]()`; insertion APIs `netlbl_af4list_add()` / `netlbl_af6list_add()` maintain widest-mask-first ordering; removal APIs mark entries invalid and delete with RCU; audit helpers format addresses and prefix lengths.
- Dependencies/integration: list traversal uses RCU; IPv6 pieces are conditional on `CONFIG_IPV6`; audit helpers are conditional on `CONFIG_AUDIT`.
- Risks/study notes: list ordering is part of lookup correctness/performance because searches return the first matching prefix. Removal sets `valid = 0` before `list_del_rcu()`, matching the header’s iteration helpers that skip invalid nodes.

## `sources/bpf-next/net/netlabel/netlabel_addrlist.h`
- Purpose: public internal header for NetLabel IPv4/IPv6 address list node types, iteration helpers, and function prototypes.
- Key symbols: `struct netlbl_af4list` / `netlbl_af6list`; `netlbl_af{4,6}list_foreach*` macros; `__af{4,6}list_valid[_rcu]()` helpers that skip invalid entries; audit helper declarations or empty stubs.
- Dependencies/integration: depends on `list_head`, RCU, IPv6 types, and optionally audit.
- Risks/study notes: the iteration macros assume the “invalid but still linked” transitional state used by the `.c` file; consumers need to respect locking/RCU expectations documented on the function declarations.
