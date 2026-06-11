## `sources/bpf-next/net/netfilter/nft_synproxy.c`
- Purpose: nftables `synproxy` expression/object that intercepts TCP SYN/ACK handshakes and delegates cookie/SYNPROXY logic to `nf_synproxy`.
- Key symbols: `struct nft_synproxy { struct nf_synproxy_info info; }`, `nft_synproxy_policy`, `nft_synproxy_do_eval()`, dual registration as `nft_expr_type` and `nft_object_type`.
- Dependencies: conntrack namespace refs via `nf_ct_netns_get/put`, per-net synproxy init/fini, TCP option parsing via `synproxy_parse_options()`, IPv4/IPv6 helpers behind `CONFIG_NF_TABLES_IPV6`.
- Integration role: valid only for `NFPROTO_IPV4/IPV6/INET` and `LOCAL_IN`/`FORWARD`; steals or drops packets by setting `regs->verdict.code`.
- Risks/study notes: runtime updates use `WRITE_ONCE/READ_ONCE` for `info`; checksum and TCP parsing failures hard-drop; `NFPROTO_INET` needs matched init/fini ordering for both families.

## `sources/bpf-next/net/netfilter/nft_tproxy.c`
- Purpose: nftables `tproxy` expression that assigns transparent proxy sockets to TCP/UDP packets in prerouting.
- Key symbols: `struct nft_tproxy { sreg_addr, sreg_port, family; }`, `nft_tproxy_eval_v4/v6()`, `nft_tproxy_init()` with register parsing.
- Dependencies: `nf_tproxy_*` socket lookups/assignment, `nf_defrag_ipv4/ipv6_enable/disable`, nft register load helpers, IPv6 support gated by `CONFIG_NF_TABLES_IPV6`.
- Integration role: expression only validates on `NF_INET_PRE_ROUTING`; supports family-specific or `NFPROTO_UNSPEC` redirection semantics.
- Risks/study notes: init enables defrag per chosen family but parse errors after enable do not show explicit unwind here; requires correct register widths for address/port and rejects ambiguous `UNSPEC + addr` configuration.

## `sources/bpf-next/net/netfilter/nft_tunnel.c`
- Purpose: nftables netdev-family tunnel support, both as read-only expression (`tunnel`) and mutable tunnel metadata object (`NFT_OBJECT_TUNNEL`).
- Key symbols: `struct nft_tunnel`, `nft_tunnel_get_eval()`, `struct nft_tunnel_obj { struct metadata_dst *md; ... }`, nested parsers for IPv4/IPv6/VXLAN/ERSPAN/Geneve options.
- Dependencies: `metadata_dst`, `ip_tunnel_info`, `vxlan_metadata`, `erspan_metadata`, `geneve_opt`, netlink nested attribute policies.
- Integration role: expression exposes tunnel path/id into registers; object builds a `metadata_dst` and attaches it to `skb_dst`, shaping egress tunnel metadata for later consumers.
- Risks/study notes: parser enforces one option-family at a time except multiple Geneve options; `opts->len` growth and `IP_TUNNEL_OPTS_MAX` bounds are critical ABI constraints; dump path mirrors parser structure and is useful for studying netlink encoding symmetry.

## `sources/bpf-next/net/netfilter/nft_xfrm.c`
- Purpose: nftables `xfrm` expression that reads IPSec/XFRM state properties into nft registers.
- Key symbols: `struct nft_xfrm`, `nft_xfrm_get_init()`, `xfrm_state_addr_ok()`, separate inbound (`sec_path`) and outbound (`dst->xfrm` chain) evaluation.
- Dependencies: `xfrm_state`, `sec_path`, `xfrm_dst`, nft register store parsing, hook validation by policy direction.
- Integration role: supports IPv4/IPv6/INET families and extracts SPI, reqid, and tunnel/beet/IPTFS addresses for rules.
- Risks/study notes: address keys are only valid for matching family plus BEET/TUNNEL/IPTFS modes; unsupported state depth or missing transform path yields `NFT_BREAK`, not drop.

## `sources/bpf-next/net/netfilter/utils.c`
- Purpose: shared netfilter utility layer for checksum validation/recomputation, family-dispatched routing, and IPv6 hop-by-hop length checking.
- Key symbols: `nf_ip_checksum`, `nf_ip6_checksum`, partial variants, `nf_checksum[_partial]`, `nf_route`, `nf_ip6_check_hbh_len`.
- Dependencies: skb checksum state machine (`CHECKSUM_COMPLETE/NONE/UNNECESSARY`), IPv4/IPv6 pseudo-header helpers, `nf_ip_route`/`nf_ip6_route`.
- Integration role: exported helpers are used by other netfilter modules needing protocol checksum verification or route lookup without duplicating family switches.
- Risks/study notes: checksum helpers mutate `skb->csum` and `skb->ip_summed`; `nf_ip6_check_hbh_len()` only validates lengths/Jumbo TLV and intentionally skips actual HBH processing.

## `sources/bpf-next/net/netfilter/x_tables.c`
- Purpose: central x_tables backend for registering matches/targets/tables, validating rule blobs, compat translation, per-net table state, and procfs exposure.
- Key symbols: `xt_register_*`, `xt_find_*`, `xt_check_match/target`, `xt_check_entry_offsets`, `xt_register_table`, `xt_replace_table`, `xt_hook_ops_alloc`, `xt_register_template`.
- Dependencies: per-family `struct xt_af` mutexed registries, per-net `struct xt_pernet`, optional `CONFIG_NETFILTER_XTABLES_COMPAT`, `CONFIG_NETFILTER_XTABLES_LEGACY`, `CONFIG_PROC_FS`.
- Integration role: all iptables/ip6tables/arptables/ebtables extensions plug into this file’s registration, lookup, user-copy, hook validation, and table lifecycle APIs.
- Risks/study notes: rule validation is heavily offset/alignment based; compat paths maintain offset delta tables; legacy table replacement relies on per-CPU seqcounts and memory barriers to swap rulesets safely.

## `sources/bpf-next/net/netfilter/xt_AUDIT.c`
- Purpose: xtables `AUDIT` target that emits audit records for matching packets.
- Key symbols: `audit_tg()`, bridge wrapper `audit_tg_ebt()`, `audit_tg_check()`, dual registration for `NFPROTO_UNSPEC` and `NFPROTO_BRIDGE`.
- Dependencies: Linux audit subsystem (`audit_log_start`, `audit_log_nf_skb`), `xt_audit_info.type` validation.
- Integration role: target is side-effect only and always returns continue (`XT_CONTINUE`/`EBT_CONTINUE`).
- Risks/study notes: `type` is validated but unused in the target body shown here; behavior is gated by global `audit_enabled`, so rules can become no-ops when auditing is off.

## `sources/bpf-next/net/netfilter/xt_CHECKSUM.c`
- Purpose: `CHECKSUM` target that forces checksum completion for eligible packets.
- Key symbols: `checksum_tg()`, `checksum_tg_check()`, IPv4 and optional IPv6 target registrations in `mangle`.
- Dependencies: skb checksum offload state (`CHECKSUM_PARTIAL`), `skb_checksum_help`, iptables entry metadata for protocol checks.
- Integration role: designed for OUTPUT/mangle-style use where software should fill transport checksums before transmission.
- Risks/study notes: checkentry explicitly warns the feature should generally be avoided; target itself does not enforce UDP-only usage, only warns when the rule is broader.

## `sources/bpf-next/net/netfilter/xt_CLASSIFY.c`
- Purpose: `CLASSIFY` target that writes `skb->priority` for qdisc classification.
- Key symbols: `classify_tg()`, per-family target registrations with hook masks for IPv4/IPv6/ARP.
- Dependencies: `xt_classify_target_info.priority`; no external subsystem state beyond skb priority consumption by traffic control.
- Integration role: pure packet metadata mutator, continuing traversal after setting priority.
- Risks/study notes: allowed hook set is narrow and family-specific; no validation beyond target size, so user-provided priority values pass through directly.

## `sources/bpf-next/net/netfilter/xt_CONNSECMARK.c`
- Purpose: `CONNSECMARK` target synchronizing SELinux/security marks between skb and conntrack entry.
- Key symbols: `secmark_save()`, `secmark_restore()`, `connsecmark_tg()`, conntrack namespace get/put in check/destroy.
- Dependencies: conntrack presence (`nf_ct_get`), ecache notifications (`IPCT_SECMARK`), tables limited to `mangle` or `security`.
- Integration role: bridges per-packet `skb->secmark` and per-connection `ct->secmark` so later packets/rules can reuse policy state.
- Risks/study notes: SAVE only copies when packet has a mark and connection does not; RESTORE only fills unmarked packets, so order relative to `SECMARK` matters.

## `sources/bpf-next/net/netfilter/xt_CT.c`
- Purpose: `CT` and `NOTRACK` targets for attaching conntrack templates, helper/timeout/ecache settings, zones, or marking packets untracked.
- Key symbols: `xt_ct_target()`, `xt_ct_tg_check[_v0/_v1/_v2]()`, helper/timeout setters, `xt_ct_tg_destroy()`, multi-revision target table.
- Dependencies: conntrack core/templates/zones/helpers/timeouts/ecache, raw table usage, family-specific L4 proto extraction from iptables entry.
- Integration role: prepares skb conntrack state before normal tracking/NAT logic sees the packet; `NOTRACK` is the minimal untracked path.
- Risks/study notes: revision handling preserves UAPI layouts while storing a kernel-only `ct` pointer; helper and timeout names must be NUL-terminated; namespace refs and helper refs need exact destroy-time cleanup.

## `sources/bpf-next/net/netfilter/xt_DSCP.c`
- Purpose: `DSCP` and revision-1 `TOS` targets for modifying IPv4/IPv6 DS field bits.
- Key symbols: `dscp_tg/dscp_tg6`, `tos_tg/tos_tg6`, `dscp_tg_check()`, registrations in `mangle`.
- Dependencies: `ipv4_get/change_dsfield`, `ipv6_get/change_dsfield`, skb writability helpers, `xt_DSCP_info` and `xt_tos_target_info`.
- Integration role: packet header mutator for QoS/policy routing workflows.
- Risks/study notes: DSCP preserves ECN via `XT_DSCP_ECN_MASK`; TOS path computes `nv` by mask/xor semantics, so study UAPI meaning of `tos_mask`/`tos_value` before assuming “set” behavior.

## `sources/bpf-next/net/netfilter/xt_HL.c`
- Purpose: IPv4 `TTL` and IPv6 `HL` targets that set/increment/decrement hop limit values.
- Key symbols: `ttl_tg()`, `hl_tg6()`, family-specific checkers validating mode and nonzero increment/decrement amount.
- Dependencies: IPv4 checksum fixup via `csum_replace2`; IPv6 requires no header checksum adjustment.
- Integration role: header mangling target in `mangle`, often used for hop-count policy or path hiding.
- Risks/study notes: arithmetic saturates to `[0,255]`; IPv4 unknown mode falls back to leaving TTL unchanged rather than dropping.

## `sources/bpf-next/net/netfilter/xt_HMARK.c`
- Purpose: `HMARK` target computing `skb->mark` from packet or conntrack tuple hashes for load distribution/sharding.
- Key symbols: `struct hmark_tuple`, `hmark_ct_set_htuple()`, IPv4/IPv6 packet tuple extractors, `hmark_hash()`, `hmark_tg_check()`.
- Dependencies: conntrack optional path, IPv6 header walking, ICMP error inner-header extraction, `jhash`, `reciprocal_scale`.
- Integration role: mark producer for later routing, queueing, or cluster policies.
- Risks/study notes: ordering normalizes src/dst and ports to make hash direction-insensitive; fragments and ICMP/ICMPv6 intentionally lose L4 entropy; flag combinations around SPI vs ports are tightly validated.

## `sources/bpf-next/net/netfilter/xt_IDLETIMER.c`
- Purpose: `IDLETIMER` target maintaining named timers exposed in sysfs and notifying userspace on expiry.
- Key symbols: global timer list, `struct idletimer_tg`, revision-0 timer vs revision-1 alarm/timer support, `idletimer_tg_show()`, create/check/destroy paths.
- Dependencies: `timer_list`, `alarmtimer`, `work_struct`, sysfs file creation under class/device `xt_idletimer/timers`, shared label-based reference counting.
- Integration role: matching packets reset named idle timers; expiry triggers `sysfs_notify` and, for v1 creation, a `KOBJ_ADD` uevent.
- Risks/study notes: label uniqueness is global within module instance, not per-rule; refcounted shared timers mean replacing a rule with different timer type for same label is rejected; v1 explicitly rejects `send_nl_msg`.

## `sources/bpf-next/net/netfilter/xt_LED.c`
- Purpose: `LED` target that drives LED triggers on packet matches.
- Key symbols: `struct xt_led_info_internal`, shared trigger list, `led_tg()`, timeout callback, check/destroy reference counting.
- Dependencies: LED trigger subsystem, timer for delayed turn-off, userspace-provided trigger ID in `xt_led_info`.
- Integration role: side-effect target that can pulse or latch LEDs based on `delay`/`always_blink`.
- Risks/study notes: trigger names must be valid NUL-terminated IDs; shared internal trigger objects mean multiple rules can reuse one LED trigger and one timer.

## `sources/bpf-next/net/netfilter/xt_LOG.c`
- Purpose: `LOG` target for IPv4/IPv6 syslog-style packet logging through netfilter logger infrastructure.
- Key symbols: `log_tg()`, `xt_log_info` validation in `log_tg_check()`, logger ref management in check/destroy.
- Dependencies: `nf_log_packet`, per-family logger acquisition via `nf_logger_find_get`, optional autoload of `nf_log_syslog` unless nft-compat path suppresses it.
- Integration role: emits log records and continues rule traversal.
- Risks/study notes: strict prefix NUL-termination and `level < 8`; module availability can affect rule insertion time due to lazy logger loading.

## `sources/bpf-next/net/netfilter/xt_MASQUERADE.c`
- Purpose: `MASQUERADE` NAT target for dynamic-source-address SNAT.
- Key symbols: IPv4 `masquerade_tg()` translating old compat range to `nf_nat_range2`, optional IPv6 `masquerade_tg6()`, notifier registration in module init/exit.
- Dependencies: conntrack namespace refs, `nf_nat_masquerade_ipv4/ipv6`, global masquerade inet notifiers.
- Integration role: postrouting `nat` target that chooses source address from outgoing interface/route state rather than fixed mapping.
- Risks/study notes: checkentry rejects explicit MAP_IPS for both families; module init must successfully register both xt targets and masquerade notifiers.

## `sources/bpf-next/net/netfilter/xt_NETMAP.c`
- Purpose: `NETMAP` NAT target implementing 1:1 subnet mapping by preserving host bits and replacing network bits.
- Key symbols: `netmap_tg4()`, `netmap_tg6()`, family-specific netmask derivation from min/max address xor, generic `nf_nat_setup_info`.
- Dependencies: conntrack, NAT core, hook-to-manip translation via `HOOK2MANIP`.
- Integration role: `nat` table target usable in prerouting/postrouting/local-in/local-out for DNAT/SNAT style subnet remapping.
- Risks/study notes: correctness depends on min/max defining a contiguous mask; checkentry enforces MAP_IPS and, for IPv4 compat form, exactly one range.

## `sources/bpf-next/net/netfilter/xt_NFLOG.c`
- Purpose: `NFLOG` target sending packet logs to nfnetlink_log userspace groups.
- Key symbols: `nflog_tg()`, `xt_nflog_info` validation, logger ref acquisition for `NF_LOG_TYPE_ULOG`.
- Dependencies: `nf_log_packet`, `nf_logger_find_get`, optional autoload of `nfnetlink_log`.
- Integration role: log-to-netlink counterpart of `LOG`; rule traversal continues.
- Risks/study notes: `flags` are masked and only `XT_NFLOG_F_COPY_LEN` is translated here; prefix must be properly terminated.

## `sources/bpf-next/net/netfilter/xt_NFQUEUE.c`
- Purpose: `NFQUEUE` target sending packets to netfilter queue(s), with multiple UAPI revisions for queue fanout and bypass flags.
- Key symbols: `nfqueue_tg[_v1/_v2/_v3]()`, global `jhash_initval`, `nfqueue_tg_check()`, four revision registrations.
- Dependencies: `nfqueue_hash`, NF verdict encoding macros, SMP CPU selection for `NFQ_FLAG_CPU_FANOUT`.
- Integration role: bridge from iptables rules to userspace packet processing queues.
- Risks/study notes: revision-specific flag masks matter; queue range must stay within 16-bit verdict space; hashing seed is initialized lazily in checkentry.

## `sources/bpf-next/net/netfilter/xt_RATEEST.c`
- Purpose: `RATEEST` target updating named rate estimators attached to net namespaces.
- Key symbols: per-net `struct xt_rateest_net` hash table, `xt_rateest_lookup/put`, `xt_rateest_tg()`, estimator creation via `gen_new_estimator`.
- Dependencies: generic stats estimator API, per-net subsystem registration, name hashing with `jhash`.
- Integration role: side-effect target feeding packet/byte counters into reusable estimators for later matching/policy.
- Risks/study notes: named estimators are shared by reference count; existing estimator parameters must match if reused; deferred free uses `kfree_rcu` after estimator kill.

## `sources/bpf-next/net/netfilter/xt_REDIRECT.c`
- Purpose: `REDIRECT` NAT target for redirecting traffic to local machine/port.
- Key symbols: `redirect_tg4()`, `redirect_tg6()`, family-specific range validation, conntrack namespace lifecycle.
- Dependencies: `nf_nat_redirect_ipv4/ipv6`, `nf_nat_range2` or IPv4 compat range structure.
- Integration role: `nat` table target restricted to prerouting/local-out, typically for local transparent services.
- Risks/study notes: explicit IP mapping is rejected because redirect chooses local address semantics; IPv4 compat structure is translated into modern range fields.

## `sources/bpf-next/net/netfilter/xt_SECMARK.c`
- Purpose: `SECMARK` target applying LSM security labels to packets.
- Key symbols: global `mode`, `checkentry_lsm()`, `secmark_tg()`, revision-0/1 adapters preserving older UAPI.
- Dependencies: LSM hooks `security_secctx_to_secid`, `security_secmark_relabel_packet`, security secmark refcount APIs.
- Integration role: packet metadata mutator for SELinux/LSM-aware firewall policy, valid only in `mangle` or `security`.
- Risks/study notes: module enforces one global mode across rules; destroy decrements LSM secmark refcount based on global mode, so mode consistency is important.

## `sources/bpf-next/net/netfilter/xt_TCPMSS.c`
- Purpose: `TCPMSS` target rewriting or appending TCP MSS option, including PMTU clamp mode.
- Key symbols: `tcpmss_mangle_packet()`, reverse-route MTU lookup via `nf_route`, IPv4/IPv6 wrappers updating outer length fields, SYN-match validators.
- Dependencies: TCP option parsing, writable/expandable skb handling, checksum repair helpers, iptables entry match iteration via `xt_ematch_foreach`.
- Integration role: TCP SYN-only header mangler used to avoid PMTU blackholes or cap MSS.
- Risks/study notes: never increases existing MSS; appends MSS only when no payload follows header and TCP option space remains; PMTU clamp only allowed on forward/output/postrouting hooks.

## `sources/bpf-next/net/netfilter/xt_TCPOPTSTRIP.c`
- Purpose: `TCPOPTSTRIP` target replacing selected TCP options with NOP bytes.
- Key symbols: `tcpoptstrip_mangle_packet()`, `optlen()`, family wrappers using direct IPv4 header length or IPv6 extension-header skipping.
- Dependencies: bitmap predicate `tcpoptstrip_test_bit`, incremental TCP checksum repair for each replaced byte.
- Integration role: `mangle`/TCP target that normalizes packets by disabling specific TCP options in place.
- Risks/study notes: does not shrink header, only NOP-fills option bytes; malformed option lengths stop scanning conservatively; fragments are ignored rather than dropped.

## `sources/bpf-next/net/netfilter/xt_TEE.c`
- Purpose: `TEE` target duplicating packets to another gateway/interface.
- Key symbols: per-net `struct tee_net`, `struct xt_tee_priv`, `tee_tg4/6()`, netdevice notifier updating cached output ifindex, static key `xt_tee_enabled`.
- Dependencies: packet duplication helpers `nf_dup_ipv4/ipv6`, per-net subsystem registration, netdevice notifier lifecycle.
- Integration role: side-effect target creating a cloned packet copy while original continues.
- Risks/study notes: `gw` cannot be zero address; optional output interface is tracked by name and can become `-1` across rename/unregister events until notifier updates it.

## `sources/bpf-next/net/netfilter/xt_TPROXY.c`
- Purpose: iptables `TPROXY` target implementing transparent proxy socket assignment for prerouting packets.
- Key symbols: shared `tproxy_tg4()` core, revision-0/1 IPv4 wrappers, IPv6 v1 target, family-specific defrag enable/disable checks.
- Dependencies: `nf_tproxy_*` lookups, defragmentation modules, packet mark update (`mark_mask`/`mark_value`), TCP/UDP protocol restriction from rule metadata.
- Integration role: `mangle`/prerouting target that binds packets to transparent listeners and accepts or drops based on lookup success.
- Risks/study notes: unlike nft `tproxy`, this target returns `NF_ACCEPT`/`NF_DROP`; rule insertion fails unless protocol is explicitly tcp/udp without inversion.

## `sources/bpf-next/net/netfilter/xt_TRACE.c`
- Purpose: `TRACE` target marking packets for netfilter tracing.
- Key symbols: `trace_tg()` sets `skb->nf_trace = 1`; check/destroy only manage logger refcount.
- Dependencies: logger availability for `NF_LOG_TYPE_LOG`, raw table registrations for IPv4/IPv6.
- Integration role: enables downstream tracing/diagnostics while continuing traversal.
- Risks/study notes: target body is trivial; insertion can still fail if no log backend is available.

## `sources/bpf-next/net/netfilter/xt_addrtype.c`
- Purpose: `addrtype` match testing source/destination address type, with revision-1 interface-limited semantics and IPv6 support.
- Key symbols: IPv4 `match_type()`, IPv6 `match_lookup_rt6()/match_type6()`, `addrtype_mt_v0/v1()`, hook and flag validators.
- Dependencies: IPv4 `inet_dev_addr_type`, IPv6 route lookup and local/anycast checks, hook-dependent interface selection via `xt_in/xt_out`.
- Integration role: classification match for local/multicast/unicast/unreachable-like address categories.
- Risks/study notes: IPv6 feature set intentionally excludes some IPv4-only types (`BROADCAST`, `BLACKHOLE`, higher enum values); hook checks prevent invalid in/out interface limitation combinations.

## `sources/bpf-next/net/netfilter/xt_bpf.c`
- Purpose: `bpf` match executing classic socket-filter BPF programs against packets.
- Key symbols: bytecode/fd/path validation helpers, revision-0 `xt_bpf_info`, revision-1 mode-aware `xt_bpf_info_v1`, `bpf_mt[_v1]()`.
- Dependencies: BPF program loaders `bpf_prog_create`, `bpf_prog_get_type`, `bpf_prog_get_type_path`, program execution helpers.
- Integration role: family-unspecified match that embeds or references BPF filters from xtables rules.
- Risks/study notes: only `BPF_PROG_TYPE_SOCKET_FILTER` is accepted; revision 1 changes execution helper to `bpf_prog_run_save_cb`, preserving skb cb handling.

## `sources/bpf-next/net/netfilter/xt_cgroup.c`
- Purpose: `cgroup` match for matching socket-associated cgroup classid or cgroup path ancestry.
- Key symbols: revisioned checkers `cgroup_mt_check_v0/v1/v2`, runtime matchers, `priv` holding resolved `struct cgroup *`.
- Dependencies: socket ownership (`skb->sk`, `sk_fullsock`, net namespace match), optional `CONFIG_CGROUP_NET_CLASSID`, cgroup path resolution APIs.
- Integration role: local-socket-oriented policy match, limited to local in/out and postrouting hooks.
- Risks/study notes: rules fail if both path and classid are specified or if neither is specified; path resolution occurs at insertion time and stores a kernel pointer requiring destroy-time `cgroup_put`.

## `sources/bpf-next/net/netfilter/xt_cluster.c`
- Purpose: `cluster` match performing deterministic node selection from conntrack tuple hash for active-active clusters.
- Key symbols: IPv4/IPv6 source-hash helpers, `xt_cluster_hash()`, multicast-packet-type fixup in `xt_cluster_mt()`, conntrack dependency in check/destroy.
- Dependencies: conntrack tuples, `jhash`, `reciprocal_scale`, packet family helpers.
- Integration role: lets each node accept only its hashed share of connections while all nodes observe traffic.
- Risks/study notes: match mutates `skb->pkt_type` for multicast-MAC/unicast-IP edge case, which is unusual for a match; relies on conntrack visibility and optional master connection hashing.

## `sources/bpf-next/net/netfilter/xt_comment.c`
- Purpose: no-op `comment` match used only to attach text metadata to rules.
- Key symbols: `comment_mt()` always returns `true`; single family-unspecified registration.
- Dependencies: only UAPI struct size enforcement through `xt_comment_info`.
- Integration role: user-visible documentation aid with zero packet semantics.
- Risks/study notes: there is intentionally no validation or side effect; useful baseline example of minimal xtables match wiring.

## `sources/bpf-next/net/netfilter/xt_connbytes.c`
- Purpose: `connbytes` match comparing conntrack packet/byte counters or average packet size against a range.
- Key symbols: `connbytes_mt()`, direction/metric switches, accounting enablement check in `connbytes_mt_check()`.
- Dependencies: conntrack accounting extension, atomic64 counter reads, optional forced enabling of conntrack accounting.
- Integration role: stateful traffic-volume match for shaping/firewall thresholds.
- Risks/study notes: requires conntrack accounting; if accounting is disabled, checkentry enables it globally for the netns and warns; inverted ranges are encoded by `to < from`.

## `sources/bpf-next/net/netfilter/xt_connlabel.c`
- Purpose: `connlabel` match that tests and optionally sets connection tracking labels.
- Key symbols: `connlabel_mt()`, options `XT_CONNLABEL_OP_INVERT/SET`, label subsystem ref management in check/destroy.
- Dependencies: conntrack labels extension and ecache notification `IPCT_LABEL`.
- Integration role: stateful tagging/matching primitive for per-connection policy.
- Risks/study notes: absent conntrack or labels extension causes the match to behave as invert-only fallback; `SET` both matches and mutates state.

## `sources/bpf-next/net/netfilter/xt_connlimit.c`
- Purpose: `connlimit` match limiting concurrent connections per masked source/destination address and conntrack zone.
- Key symbols: `connlimit_mt()`, per-family key construction, backend allocator `nf_conncount_init()`, hotdrop on count failure.
- Dependencies: conntrack, zone extraction, `nf_conncount_count_skb`.
- Integration role: stateful admission-control match for per-host or per-subnet connection caps.
- Risks/study notes: count backend failure sets `par->hotdrop`; IPv6 keys include masked address plus zone id, IPv4 uses masked 32-bit address plus zone id.
