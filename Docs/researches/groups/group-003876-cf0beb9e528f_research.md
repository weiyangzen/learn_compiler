## `sources/bpf-next/include/uapi/linux/netfilter/nf_tables.h`
Purpose: primary `nf_tables` UAPI/ABI header for netlink control of tables, chains, rules, sets, expressions, objects, flowtables, and trace events. Important symbols: `enum nf_tables_msg_types`, large families of `NFTA_*` attribute enums, register/verdict enums, object IDs, size/name limits; dependencies are netlink/NLA conventions and external families like conntrack/NAT types referenced in comments. Integration role: shared schema for nft userspace and kernel parsers; risks/study notes: enum order and numeric values are ABI, many nested attributes are type-coupled, compatibility aliases (`NFT_BITWISE_BOOL`, old register layout) matter when decoding older rulesets.

## `sources/bpf-next/include/uapi/linux/netfilter/nf_tables_compat.h`
Purpose: UAPI for nftables compatibility wrappers around xtables targets/matches. Important symbols: `NFTA_TARGET_*`, `NFTA_MATCH_*`, `NFTA_COMPAT_*`, `NFT_COMPAT_NAME_MAX`, `NFNL_MSG_COMPAT_GET`; dependency is nfnetlink subsystem `NFNL_SUBSYS_NFT_COMPAT`. Integration role: identifies legacy xt extension metadata carried through nft compat expressions; risks/study notes: fixed name/revision layout is ABI-sensitive and intentionally minimal.

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink.h`
Purpose: base nfnetlink transport header and subsystem/group numbering. Important symbols: `struct nfgenmsg`, `NFNL_SUBSYS_*`, `NFNL_MSG_BATCH_BEGIN/END`, `enum nfnl_batch_attributes`; depends on `linux/types.h` and userspace compat macros in `nfnetlink_compat.h`. Integration role: all netfilter netlink families build message type encoding and batching on this file; risks/study notes: subsystem IDs and message split (`subsys`,`op`) are wire ABI.

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_acct.h`
Purpose: accounting object netlink ABI for nfnetlink accounting/quota reporting. Important symbols: `enum nfnl_acct_msg_types`, `nfnl_acct_flags`, `nfnl_acct_type`, nested filter attrs; dependencies are nfnetlink attribute conventions only. Integration role: configures/readbacks named accounting objects used by userspace monitoring and quota logic; risks/study notes: `NFACCT_F_OVERQUOTA` is kernel-only state and should not be treated as a userspace-settable flag.

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_compat.h`
Purpose: old userspace-only nfnetlink attribute helpers kept for compatibility. Important symbols: `struct nfattr`, `NFA_*` alignment/walking macros, legacy multicast masks; depends on `linux/types.h` and only exposes content outside `__KERNEL__`. Integration role: older libnetfilter/libiptc style parsers can still build and walk nfnetlink attribute payloads; risks/study notes: these macros predate generic `nlattr`, so mixing old/new attribute helpers can cause parsing mistakes.

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_conntrack.h`
Purpose: conntrack/expectation netlink schema. Important symbols: `IPCTNL_MSG_*`, large `CTA_*` attribute enums for tuples, protoinfo, counters, NAT, expectations, stats, filters; depends on `nfnetlink.h`. Integration role: central ABI for ctnetlink dumps, updates, stats, NAT/expectation objects, and userland conntrack tools; risks/study notes: many enums contain deprecated aliases/obsolete fields, and nested attribute interpretation depends strictly on parent type.

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_cthelper.h`
Purpose: netlink ABI for conntrack helper registration/policy. Important symbols: `NFNL_MSG_CTHELPER_*`, `NFCTH_*` attribute families for helper tuple, policy sets, and status. Integration role: lets userspace describe helper instances and expectation policies; risks/study notes: multiple policy-set slots are explicit ABI and not an extensible list.

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_cttimeout.h`
Purpose: netlink schema for protocol-specific conntrack timeout tables. Important symbols: `IPCTNL_MSG_TIMEOUT_*`, `CTA_TIMEOUT_*` plus per-protocol timeout attribute enums for TCP/UDP/SCTP/DCCP/ICMP/GRE; depends on `nfnetlink.h`. Integration role: userspace can define named timeout policies and defaults; risks/study notes: protocol-specific nested payload type must match `L4PROTO`, and `CTNL_TIMEOUT_NAME_MAX` constrains names.

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_hook.h`
Purpose: netlink dump interface for registered netfilter hooks. Important symbols: `NFNLA_HOOK_*`, `NFNLA_HOOK_INFO_*`, `NFNLA_CHAIN_*`, `enum nfnl_hook_chaintype`, `NFNLA_HOOK_BPF_ID`. Integration role: exposes hook number/priority/device plus either nft chain metadata or BPF program IDs; risks/study notes: `NFNLA_HOOK_INFO_DESC` payload type changes with `INFO_TYPE`, so decoders must branch correctly.

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_log.h`
Purpose: NFLOG packet/configuration wire format. Important symbols: packet header/timestamp/hw structs, `NFULA_*` packet attrs, config command/mode structs, `NFULNL_COPY_*`, config flags; depends on `nfnetlink.h`. Integration role: userspace log daemons consume packet metadata/payload and configure queue behavior; risks/study notes: packed structs and VLAN nested attrs are wire-format sensitive.

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_osf.h`
Purpose: OS fingerprinting netlink/data structures shared with xtables/nft OSF code. Important symbols: fingerprint structs (`nf_osf_user_finger`, `nf_osf_nlmsg`), option/window enums, match flags/log levels/TTL modes; depends on IP/TCP header structs. Integration role: represents learned fingerprints and OSF control messages; risks/study notes: embedded protocol headers and option arrays make layout/endianness important.

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_queue.h`
Purpose: NFQUEUE packet/verdict/configuration ABI. Important symbols: packet/verdict/config structs, `NFQA_*` attrs, queue config flags, skb-info flags; depends on `nfnetlink.h`. Integration role: userland queue handlers receive packets and return verdicts, optionally with mark/conntrack/security metadata; risks/study notes: packed headers and evolving flags (`GSO`, `SECCTX`, `UID_GID`) must be version-aware.

## `sources/bpf-next/include/uapi/linux/netfilter/x_tables.h`
Purpose: common xtables match/target/counter ABI used by IPv4, IPv6, ARP, and bridge tables. Important symbols: `xt_entry_match`, `xt_entry_target`, `XT_ALIGN`, standard/error targets, counter structs, iteration macros; depends on basic types/const alignment helpers. Integration role: foundational binary layout for rules containing extension blobs; risks/study notes: alignment and `match_size`/`target_size` arithmetic are critical, and some structs embed kernel-only pointers that userspace must treat as opaque padding.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_AUDIT.h`
Purpose: target info for `AUDIT` xt target. Important symbols: `XT_AUDIT_TYPE_*`, `struct xt_audit_info { __u8 type; }`. Integration role: tiny ABI mapping a rule to audit accept/drop/reject categories; risks/study notes: numeric type is the whole payload, so revision changes would require a new struct.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_CHECKSUM.h`
Purpose: target payload for checksum-filling target. Important symbols: `XT_CHECKSUM_OP_FILL`, `struct xt_CHECKSUM_info`. Integration role: tells kernel to fill checksum fields, typically for bridged/virt traffic; risks/study notes: only one bit is defined, so unknown bits should be rejected by consumers.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_CLASSIFY.h`
Purpose: target payload for packet classifier priority setting. Important symbol: `struct xt_classify_target_info { __u32 priority; }`. Integration role: passes tc priority/classid-like value from iptables rule to kernel; risks/study notes: semantics depend on surrounding qdisc/classifier stack, not this header.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_CONNMARK.h`
Purpose: compatibility wrapper exposing modern connmark header through old target filename. Important symbol: include of `xt_connmark.h`. Integration role: preserves source compatibility for code including `xt_CONNMARK.h`; risks/study notes: real ABI lives in the included header.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_CONNSECMARK.h`
Purpose: target info for copying/restoring security marks between packet and conntrack state. Important symbols: `CONNSECMARK_SAVE`, `CONNSECMARK_RESTORE`, `struct xt_connsecmark_target_info`. Integration role: one-byte mode selector for SELinux/LSM-related workflows; risks/study notes: only two modes are defined.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_CT.h`
Purpose: target payload for conntrack manipulation/attachment. Important symbols: `XT_CT_*` flag bits, `xt_ct_target_info` and `_v1` with zone/events/helper/timeout plus kernel pointer. Integration role: rules can disable tracking or assign helper/zone/timeout policy; risks/study notes: versioned structs change userspace-visible payload size, and embedded pointer is kernel-private padding.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_DSCP.h`
Purpose: target payloads for setting DSCP/TOS. Important symbols: `xt_DSCP_info`, `xt_tos_target_info`, plus include of match-side `xt_dscp.h`. Integration role: write-side complement to DSCP/TOS matches; risks/study notes: values are raw header-field encodings, so callers must pre-mask/shift correctly.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_HMARK.h`
Purpose: target payload for hashed mark assignment. Important symbols: flag enum (`XT_HMARK_*`), `union hmark_ports`, `struct xt_hmark_info` with addr/port masks, hash seed, modulus, offset; depends on `union nf_inet_addr`. Integration role: deterministic mark generation from flow keys for load spreading or policy routing; risks/study notes: packed bit meaning comes from `flags`, so incorrect combinations change hashing semantics.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_IDLETIMER.h`
Purpose: target payload for idle timer triggers. Important symbols: `MAX_IDLETIMER_LABEL_SIZE`, `XT_IDLETIMER_ALARM`, `idletimer_tg_info` and `_v1` with timeout/label/type/pointer. Integration role: creates named timers and optional netlink signaling for Android-like power policies; risks/study notes: revisioned struct adds fields while preserving label size and pointer alignment.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_LED.h`
Purpose: target payload for LED trigger signaling. Important symbols: `struct xt_led_info` with fixed ID, `always_blink`, `delay`, opaque pointer. Integration role: lets firewall events toggle LED subsystem triggers; risks/study notes: fixed 27-byte ID and internal pointer make layout stability important.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_LOG.h`
Purpose: shared LOG target flags and payload. Important symbols: `XT_LOG_*` flag bits, `XT_LOG_MASK`, `struct xt_log_info`. Integration role: common log prefix/level/options ABI used by xt logging targets; risks/study notes: comments note coupling with `nf_log.h` flag values.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_MARK.h`
Purpose: compatibility wrapper exposing `xt_mark.h` through legacy include name. Integration role: keeps older userspace sources building; risks/study notes: actual structs are in the included header.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_NFLOG.h`
Purpose: target payload for NFLOG logging. Important symbols: default group/threshold, `XT_NFLOG_F_COPY_LEN`, `struct xt_nflog_info`. Integration role: controls nflog group, copy length, prefix, and batching threshold; risks/study notes: copy length is only meaningful when flagged.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_NFQUEUE.h`
Purpose: target payloads for steering packets into NFQUEUE. Important symbols: `xt_NFQ_info` through `_v3`, queue count, bypass/fanout flags. Integration role: rules direct packets to one or more queue numbers with versioned semantics; risks/study notes: revisions changed field meaning from bare `bypass` to bitmask flags.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_RATEEST.h`
Purpose: target payload for creating/updating named rate estimators. Important symbol: `struct xt_rateest_target_info` with interface-sized name, interval, ewma log, opaque pointer. Integration role: kernel rate estimators can then be referenced by matches; risks/study notes: estimator object identity is name-based.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_SECMARK.h`
Purpose: target payload for assigning LSM security marks. Important symbols: `SECMARK_MODE_SEL`, `SECMARK_SECCTX_MAX`, two struct revisions with `mode`, `secctx`, `secid`. Integration role: bridges userspace rule language to kernel security labeling; risks/study notes: revision changed field order, so consumers must use correct revision.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_SYNPROXY.h`
Purpose: thin alias layer from xtables to generic `nf_synproxy` definitions. Important symbols: `XT_SYNPROXY_OPT_*` aliases and `#define xt_synproxy_info nf_synproxy_info`. Integration role: avoids duplicating ABI between nft and xt synproxy paths; risks/study notes: actual structure lives elsewhere.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_TCPMSS.h`
Purpose: target payload for setting/clamping TCP MSS. Important symbols: `struct xt_tcpmss_info`, `XT_TCPMSS_CLAMP_PMTU`. Integration role: used by mangle rules to rewrite MSS or derive from PMTU; risks/study notes: `0xffff` is a sentinel, not a literal MSS.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_TCPOPTSTRIP.h`
Purpose: target payload for stripping selected TCP options. Important symbols: bitmap helpers and `struct xt_tcpoptstrip_target_info { __u32 strip_bmap[8]; }`. Integration role: userspace builds a 256-bit option mask; risks/study notes: bit operations are ABI-visible and assume option number indexing.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_TEE.h`
Purpose: target payload for packet cloning/teeing. Important symbols: `struct xt_tee_tginfo` with gateway address, output interface name, opaque private pointer; depends on `union nf_inet_addr`. Integration role: duplicates traffic to another nexthop/interface; risks/study notes: fixed interface buffer size and private pointer padding are part of the binary layout.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_TPROXY.h`
Purpose: target payloads for transparent proxy redirection. Important symbols: original and v1 structs with mark mask/value, local addr, local port; v1 generalizes to `union nf_inet_addr`. Integration role: rules redirect packets to local sockets while marking for routing; risks/study notes: struct revision matters for IPv6-capable userspace.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_addrtype.h`
Purpose: match payload for route-address-type classification. Important symbols: invert/limit flags, shifted `XT_ADDRTYPE_*` masks, v0 and v1 info structs. Integration role: matches LOCAL/MULTICAST/BROADCAST/etc. address types, optionally interface-limited; risks/study notes: v0 used separate invert fields, v1 folds behavior into flags.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_bpf.h`
Purpose: match payload for classic/eBPF-backed packet filters. Important symbols: instruction/path limits, `xt_bpf_info`, `xt_bpf_modes`, `xt_bpf_info_v1` with fd/path/bytecode union and kernel program pointer. Integration role: embeds cBPF or references pinned/ELF-loaded programs from xt rules; risks/study notes: fixed max instruction count and revisioned union require careful size selection.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_cgroup.h`
Purpose: match payloads for cgroup/classid matching. Important symbols: three revision structs, `XT_CGROUP_PATH_MAX`, path/classid/invert flags, opaque `priv`. Integration role: matches traffic by cgroup v1 classid or path-based cgroup ancestry; risks/study notes: v1 uses `PATH_MAX` while v2 hard-caps to 512 for ABI stability.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_cluster.h`
Purpose: match payload for packet clustering decisions. Important symbols: `XT_CLUSTER_F_INV`, `xt_cluster_match_info`, `XT_CLUSTER_NODES_MAX`. Integration role: consistent-hash style distribution across cluster nodes; risks/study notes: `node_mask` and `total_nodes` semantics must remain aligned with kernel hashing code.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_comment.h`
Purpose: no-op metadata payload for rule comments. Important symbol: `XT_MAX_COMMENT_LEN`, `struct xt_comment_info`. Integration role: stores userspace annotation in ruleset blobs; risks/study notes: comment text is ABI payload but semantically ignored by packet path.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_connbytes.h`
Purpose: match payload for per-connection byte/packet counters. Important symbols: `xt_connbytes_what`, `xt_connbytes_direction`, `xt_connbytes_info` with aligned 64-bit range. Integration role: matches conntrack packet/byte/avgpkt values by direction; risks/study notes: alignment macros matter for 32/64-bit userland compatibility.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_connlabel.h`
Purpose: match/target payload for conntrack labels. Important symbols: `XT_CONNLABEL_MAXBIT`, option bits `INVERT` and `SET`, `xt_connlabel_mtinfo`. Integration role: tests or sets a specific connlabel bit on conntrack entries; risks/study notes: max label bit is fixed by ABI.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_connlimit.h`
Purpose: match payload for connection count limiting. Important symbols: address mask union, `limit`, flags `INVERT`/`DADDR`, opaque `nf_conncount_data *`. Integration role: counts concurrent connections per masked source/destination; risks/study notes: userspace-visible union differs under `__KERNEL__`, and pointer field is padding only.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_connmark.h`
Purpose: real connmark target/match ABI. Important symbols: target modes `SET/SAVE/RESTORE`, shift directions, `xt_connmark_tginfo1/2`, `xt_connmark_mtinfo1`. Integration role: copies/transforms marks between packet and conntrack state; risks/study notes: revision 2 added shift semantics without changing basic mark/mask fields.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_conntrack.h`
Purpose: match payloads for rich conntrack state/tuple matching. Important symbols: state bit macros, extensive `XT_CONNTRACK_*` flag set, three revision structs with addr/port/state/status ranges; depends on `nf_conntrack_tuple_common.h`. Integration role: powers `-m conntrack` by exposing conntrack tuples, status, expires, direction; risks/study notes: revisions change field widths and port-range representation.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_cpu.h`
Purpose: match payload for CPU-local packet selection. Important symbol: `xt_cpu_info { cpu, invert; }`. Integration role: matches packets handled on a given CPU, useful with RPS/RFS or queue pinning; risks/study notes: semantics depend on runtime CPU mapping, not stable flow identity.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_dccp.h`
Purpose: DCCP match payload. Important symbols: source/dest port ranges, type mask, option, flag and invert masks. Integration role: enables protocol-specific filtering on DCCP headers; risks/study notes: `flags` chooses which tests are active, so unset fields are ignored.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_devgroup.h`
Purpose: match payload for interface-group matching. Important symbols: `xt_devgroup_flags`, group/mask fields for src/dst devices. Integration role: lets rules match kernel device-group metadata rather than names; risks/study notes: behavior depends on devgroup assignments external to this ABI.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_dscp.h`
Purpose: DSCP/TOS match ABI. Important symbols: `XT_DSCP_MASK/SHIFT/MAX`, `xt_dscp_info`, `xt_tos_match_info`. Integration role: shared by IPv4/IPv6 DSCP and TOS matches and reused by ECN code; risks/study notes: callers must distinguish DSCP value encoding from full header byte encoding.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_ecn.h`
Purpose: ECN match ABI. Important symbols: `XT_ECN_*` op bits, `XT_ECN_IP_MASK`, `xt_ecn_info` union for IP/TCP tests. Integration role: matches ECN bits in IP or TCP headers; risks/study notes: operation bitmask determines which subfields are meaningful.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_esp.h`
Purpose: ESP match payload. Important symbols: SPI range struct and invert mask definitions. Integration role: matches IPsec ESP packets by SPI; risks/study notes: only SPI inversion is supported.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_hashlimit.h`
Purpose: hashlimit match/target ABI for rate limiting keyed by flow fields. Important symbols: scaling constants, hash mode bits, `hashlimit_cfg{,1,2,3}`, revisioned `xt_hashlimit_mtinfo*`; depends on `limits.h` and `if.h`. Integration role: configures per-key token buckets and rate comparisons; risks/study notes: revisions change integer widths and add masks/interval, so userspace/kernel revision matching is important.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_helper.h`
Purpose: helper-name match payload. Important symbols: `xt_helper_info` with `invert` and 30-byte name. Integration role: matches conntrack helper assignment by name; risks/study notes: simple fixed-size string ABI.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_ipcomp.h`
Purpose: IPComp match payload. Important symbols: SPI range, reserved-field test flag, invert mask. Integration role: protocol-specific match for IPComp headers; risks/study notes: only SPI inversion defined.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_iprange.h`
Purpose: source/destination address-range match payload. Important symbols: flag bits `IPRANGE_SRC/DST/...`, `xt_iprange_mtinfo` with `nf_inet_addr` min/max pairs. Integration role: matches IPv4 or IPv6 addresses by inclusive range; risks/study notes: flags choose which endpoints are active and whether to negate.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_ipvs.h`
Purpose: match payload for IPVS connection metadata. Important symbols: bitmask flags for protocol/virtual addr/dir/method/portctl, `xt_ipvs_mtinfo`. Integration role: filters packets associated with IPVS stateful load balancing; risks/study notes: `bitmask` and `invert` jointly control field interpretation.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_l2tp.h`
Purpose: L2TP match ABI. Important symbols: `xt_l2tp_type`, field-selection bits, `xt_l2tp_info`. Integration role: supports matching tunnel/session/version/type values; risks/study notes: payload validity depends on `flags` telling kernel which fields to inspect.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_length.h`
Purpose: packet length match payload. Important symbol: `xt_length_info { min, max, invert; }`. Integration role: basic length-range match; risks/study notes: compact ABI with no explicit revisioning.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_limit.h`
Purpose: original rate-limit match ABI. Important symbols: `XT_LIMIT_SCALE`, `xt_rateinfo` token-bucket fields and `xt_limit_priv *`. Integration role: userspace passes average/burst while kernel fills runtime credit fields; risks/study notes: old ABI exposes internal-looking fields that userspace should not depend on.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_mac.h`
Purpose: MAC address match payload. Important symbol: `xt_mac_info` with source address and invert flag. Integration role: matches Ethernet source MAC; risks/study notes: narrow Ethernet-only struct, no masks.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_mark.h`
Purpose: real packet mark match/target ABI. Important symbols: `xt_mark_tginfo2`, `xt_mark_mtinfo1`. Integration role: set packet mark or match mark/mask combinations; risks/study notes: mask semantics are critical for compatibility with policy routing rules.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_multiport.h`
Purpose: match payload for many-port comparisons. Important symbols: direction enum, `XT_MULTI_PORTS`, old and v1 structs with per-port flags and invert. Integration role: encodes up to 15 ports or port-ranges compactly; risks/study notes: v1 adds `pflags` meaning, so old blobs cannot express ranges the same way.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_nfacct.h`
Purpose: xt match payload referencing nfnetlink accounting objects. Important symbols: `xt_nfacct_match_info{,_v1}` with `NFACCT_NAME_MAX`-sized name and opaque pointer; depends on `nfnetlink_acct.h`. Integration role: rules can consult named accounting objects; risks/study notes: v1 only tightens pointer alignment.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_osf.h`
Purpose: xt wrapper/alias layer around `nfnetlink_osf.h`. Important symbols: flag/log/TTL aliases and typedef-like macros to `nf_osf_*` types. Integration role: keeps xt OS fingerprint module ABI synced with generic OSF definitions; risks/study notes: actual payload semantics are defined in the included OSF header.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_owner.h`
Purpose: owner match ABI for UID/GID/socket state. Important symbols: `XT_OWNER_*` bits and `xt_owner_match_info` ranges plus `match`/`invert` masks. Integration role: filters locally generated packets by process ownership or socket presence; risks/study notes: only meaningful in local-output contexts.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_physdev.h`
Purpose: bridge physical-device match ABI. Important symbols: op bits, `xt_physdev_info` with in/out device names and wildcard masks. Integration role: matches bridged packets by enslaved physical device context; risks/study notes: string-mask semantics are inherited from xtables iface matching.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_pkttype.h`
Purpose: packet-type match payload. Important symbol: `xt_pkttype_info { pkttype, invert; }`. Integration role: matches L2 packet type classifications such as broadcast/multicast/host; risks/study notes: integer values come from skb packet type definitions outside this file.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_policy.h`
Purpose: IPsec/XFRM policy match ABI. Important symbols: `XT_POLICY_MAX_ELEM`, mode/flag enums, `xt_policy_spec`, `xt_policy_elem`, `xt_policy_info`; depends on `nf_inet_addr`/`in_addr`/`in6_addr`. Integration role: matches one or more transformed tunnel/transport policy elements; risks/study notes: kernel/userspace union layout differs by address type wrapper, so only UAPI structs should be used directly.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_quota.h`
Purpose: quota match/target ABI. Important symbols: `XT_QUOTA_INVERT`, `xt_quota_info` with aligned 64-bit quota and opaque priv pointer. Integration role: decrements and tests byte quota across packets; risks/study notes: `pad` exists for alignment and should be preserved.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_rateest.h`
Purpose: rate-estimator match ABI. Important symbols: match flags/modes and `xt_rateest_match_info` with two estimator names, thresholds, and opaque pointers. Integration role: compares absolute or relative measured rates from named estimators; risks/study notes: flag combinations determine which fields (`bps*`,`pps*`) are interpreted.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_realm.h`
Purpose: route-realm match payload. Important symbol: `xt_realm_info { id, mask, invert; }`. Integration role: matches `skb->dst->tclassid`-style realm metadata; risks/study notes: semantics depend on routing configuration rather than packet headers.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_recent.h`
Purpose: recent-list match ABI. Important symbols: flag bits for check/set/update/remove/TTL/reap, name length, two struct revisions adding `mask`. Integration role: stateful list-based rate/recency policies keyed by source or destination; risks/study notes: meaning of `check_set` is bitwise and version 1 changes keying with subnet masks.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_rpfilter.h`
Purpose: reverse-path-filter match payload. Important symbols: loose/valid-mark/accept-local/invert bits, `xt_rpfilter_info`. Integration role: applies routing lookup-based anti-spoof checks inside xtables; risks/study notes: option mask is only exposed under `__KERNEL__`, so userspace should stick to documented bits.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_sctp.h`
Purpose: SCTP match ABI. Important symbols: port flags, chunk bitmap utilities, `xt_sctp_flag_info`, `xt_sctp_info`, inline chunkmap helpers. Integration role: matches SCTP ports, chunk presence, and per-chunk flags; risks/study notes: bitmap helper macros/inline functions are part of expected userspace tooling behavior.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_set.h`
Purpose: xtables interface to ipset membership/add/delete/map operations across multiple revisions. Important symbols: `xt_set_info_v0`, `xt_set_info`, revisioned match/target structs through v4, flags like `IPSET_SRC/DST/MATCH_INV`; depends on `ip_set.h`. Integration role: bridges firewall rules to ipset object IDs and counter matching; risks/study notes: revisions add dimensions, counters, mapping, and timeout fields while preserving older layouts.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_socket.h`
Purpose: socket match ABI. Important symbols: `XT_SOCKET_*` flags and three revision structs with one-byte `flags`. Integration role: matches packets that can be associated with sockets, optionally restoring socket mark; risks/study notes: supported flag set expands by revision (`TRANSPARENT`, `NOWILDCARD`, `RESTORESKMARK`).

## `sources/bpf-next/include/uapi/linux/netfilter/xt_state.h`
Purpose: legacy state match ABI. Important symbols: state bit macros and `xt_state_info`. Integration role: older `-m state` interface over conntrack state bits; risks/study notes: depends on external `IP_CT_*` constants and is effectively a compatibility layer over conntrack.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_statistic.h`
Purpose: probabilistic/nth-packet match ABI. Important symbols: mode enum, invert flag, `xt_statistic_info` union for random or nth mode, opaque master pointer. Integration role: implements sampling and nth-packet selection; risks/study notes: union interpretation depends on `mode`.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_string.h`
Purpose: text-search match ABI. Important symbols: algorithm/pattern size limits, invert/ignorecase flags, `xt_string_info` with offsets and `ts_config *`. Integration role: passes Boyer-Moore/KMP-like search parameters into kernel textsearch; risks/study notes: pattern length and algorithm name are fixed-size ABI fields.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_tcpmss.h`
Purpose: TCP MSS match payload. Important symbol: `xt_tcpmss_match_info { mss_min, mss_max, invert; }`. Integration role: filters SYN packets by advertised MSS range; risks/study notes: independent from the target-side `xt_TCPMSS.h`.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_tcpudp.h`
Purpose: shared TCP/UDP match ABI. Important symbols: `xt_tcp`, `xt_udp`, inverse flag masks for ports/flags/options. Integration role: core port/protocol matching structures reused by IPv4 and IPv6 frontends; risks/study notes: port numbers are host byte order by historical ABI.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_time.h`
Purpose: time/date match ABI. Important symbols: `xt_time_info`, flags `XT_TIME_LOCAL_TZ` and `XT_TIME_CONTIGUOUS`, all-days/all-weekdays constants. Integration role: lets rules match calendar windows and weekday masks; risks/study notes: userspace must encode daytime as seconds and monthdays as bitmap.

## `sources/bpf-next/include/uapi/linux/netfilter/xt_u32.h`
Purpose: generic u32-expression match ABI. Important symbols: op enum, location/value elements, `XT_U32_MAXSIZE`, `xt_u32_test`, `xt_u32`. Integration role: compact instruction-like format for extracting header fields and comparing ranges; risks/study notes: fixed-size arrays cap expression complexity and are ABI-visible.

## `sources/bpf-next/include/uapi/linux/netfilter_arp.h`
Purpose: ARP-family hook numbering for netfilter. Important symbols: `NF_ARP`, `NF_ARP_IN/OUT/FORWARD`, `NF_ARP_NUMHOOKS`. Integration role: underpins arp_tables hook arrays and policy positions; risks/study notes: PF_ARP absence is encoded as `NF_ARP 0`.

## `sources/bpf-next/include/uapi/linux/netfilter_arp/arp_tables.h`
Purpose: ARP tables rule/table ABI. Important symbols: aliasing to `x_tables`, `struct arpt_arp`, `arpt_entry`, socket option numbers, get/replace/get_entries structs, `arpt_get_target`; depends on `netfilter_arp.h` and `x_tables.h`. Integration role: userspace builds full ARP firewall tables with match blobs and targets; risks/study notes: network-byte-order comments and required zeroed padding are explicit ABI requirements.

## `sources/bpf-next/include/uapi/linux/netfilter_arp/arpt_mangle.h`
Purpose: target payload for ARP packet mangling. Important symbols: `struct arpt_mangle`, `ARPT_MANGLE_*` field flags, `ARPT_MANGLE_MASK`. Integration role: rewrites ARP sender/target MAC/IP fields and returns a standard verdict; risks/study notes: `target` stores ebtables-like verdict integer semantics.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge.h`
Purpose: bridge-family hook numbers and priorities. Important symbols: `NF_BR_*` hooks, `NF_BR_NUMHOOKS`, `enum nf_br_hook_priorities`; depends on Ethernet/VLAN/PPPoE type headers. Integration role: shared constants for ebtables and bridge netfilter hook ordering; risks/study notes: priority values are ordering ABI for bridge path components.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_802_3.h`
Purpose: match ABI for IEEE 802.3/LLC/SNAP frames. Important symbols: bitmasks, LLC header structs, `ebt_802_3_hdr`, `ebt_802_3_info`. Integration role: bridge rules can inspect DSAP/SSAP/control and SNAP type; risks/study notes: protocol parsing depends on control-field length distinction (`IS_UI`).

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_among.h`
Purpose: match ABI for MAC/(optional IP) set membership using wormhash tables. Important symbols: tuple/hash structs, size/accessor macros, `ebt_among_info`, negate flags. Integration role: embeds read-mostly hash tables directly in rule blobs for bridge matching; risks/study notes: offset-based self-relative layout is easy to parse incorrectly if struct packing changes.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_arp.h`
Purpose: bridge ARP match ABI. Important symbols: `EBT_ARP_*` bitmasks, `ebt_arp_info` with opcode/type/IP/MAC masks and invert flags. Integration role: bridge rules can inspect ARP contents without leaving L2 path; risks/study notes: bitmask and invflags reuse the same flag space.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_arpreply.h`
Purpose: target payload for ARP reply generation. Important symbols: `ebt_arpreply_info` and target name macro. Integration role: synthesize replies with a configured MAC; risks/study notes: target stores verdict-like `int target`.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_ip.h`
Purpose: bridge match ABI for IPv4 payloads. Important symbols: field bitmasks, `ebt_ip_info` unions for ports/ICMP/IGMP. Integration role: ebtables can inspect embedded IPv4 headers while staying in bridge tables; risks/study notes: union interpretation depends on `protocol` and `bitmask`.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_ip6.h`
Purpose: bridge match ABI for IPv6 payloads. Important symbols: IPv6 address fields, tclass/protocol masks, unions for ports/ICMPv6, `ebt_ip6_info`. Integration role: analogous to `ebt_ip.h` for IPv6 bridge filtering; risks/study notes: protocol-specific union decoding is required.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_limit.h`
Purpose: bridge-table rate-limit match ABI. Important symbols: `EBT_LIMIT_SCALE`, `ebt_limit_info` token-bucket fields. Integration role: bridge analogue of `xt_limit`; risks/study notes: exposes runtime bookkeeping fields, so userspace should only set documented rate/burst values.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_log.h`
Purpose: bridge log watcher payload. Important symbols: `EBT_LOG_*` mask bits, prefix size, `ebt_log_info`, watcher name macro. Integration role: logs bridge frames with optional higher-layer decode flags; risks/study notes: `EBT_LOG_NFLOG` is excluded from `EBT_LOG_MASK`, signalling special compatibility handling.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_mark_m.h`
Purpose: bridge mark match payload. Important symbols: `EBT_MARK_AND/OR`, `ebt_mark_m_info`, watcher name macro. Integration role: matches frame mark using AND/OR-style semantics; risks/study notes: uses `unsigned long`, so 32/64-bit userspace compatibility deserves attention.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_mark_t.h`
Purpose: bridge mark target payload. Important symbols: encoded `MARK_*_VALUE` action constants and `ebt_mark_t_info`. Integration role: reuses verdict integer bits to carry mark set/or/and/xor actions compatibly; risks/study notes: action encoding is intentionally bit-level ABI trickery.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_nat.h`
Purpose: bridge NAT target payload. Important symbols: `NAT_ARP_BIT`, `ebt_nat_info`, target-name macros `snat`/`dnat`. Integration role: rewrites destination/source MAC at bridge layer; risks/study notes: target integer again carries verdict semantics.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_nflog.h`
Purpose: bridge NFLOG watcher payload. Important symbols: prefix size, default group/threshold, `ebt_nflog_info`. Integration role: L2 equivalent of xt NFLOG; risks/study notes: `EBT_NFLOG_MASK` is currently zero, so flags field is effectively reserved.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_pkttype.h`
Purpose: bridge packet-type match payload. Important symbol: `ebt_pkttype_info`. Integration role: matches Ethernet packet type within ebtables; risks/study notes: tiny ABI with explicit target-name macro.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_redirect.h`
Purpose: bridge redirect target payload. Important symbols: `ebt_redirect_info`, target-name macro. Integration role: redirects frames locally with a standard verdict result; risks/study notes: payload is just the verdict integer.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_stp.h`
Purpose: bridge STP match ABI. Important symbols: many field bitmasks, `ebt_stp_config_info`, `ebt_stp_info`. Integration role: matches spanning-tree BPDUs on type, root/sender IDs, timers, etc.; risks/study notes: large config struct packs many low/high ranges and MAC masks, so zero-initialization matters.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_vlan.h`
Purpose: bridge VLAN match ABI. Important symbols: ID/prio/encap bits, `ebt_vlan_info`. Integration role: filters 802.1Q-tagged frames by VID, PCP, encapsulated EtherType; risks/study notes: comments encode valid ranges and invert semantics.

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebtables.h`
Purpose: core ebtables rule/table ABI. Important symbols: verdict constants, `ebt_replace`, `ebt_entries`, `ebt_entry_match/watcher/target`, `ebt_entry`, socket option numbers, iteration macros; depends on bridge hook constants. Integration role: full bridge firewall table format with chained entry blocks and separate watcher stage; risks/study notes: the `bitmask==0`/`distinguisher` hack distinguishes chain headers from rules, and offset validation is critical.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4.h`
Purpose: IPv4-family hook numbers and priorities. Important symbols: `NF_IP_*` hooks for userspace compat, `nf_ip_hook_priorities`, `SO_ORIGINAL_DST`. Integration role: shared ordering constants for iptables/nat/conntrack and socket original-dst retrieval; risks/study notes: priorities are part of hook ordering ABI.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ip_tables.h`
Purpose: core iptables IPv4 rule/table ABI. Important symbols: `ipt_ip`, flag/invert masks, `ipt_entry`, control socket options, `ipt_getinfo/replace/get_entries`, ICMP match struct, `ipt_get_target`; depends on `x_tables.h` and IPv4 hook constants. Integration role: canonical binary format for IPv4 rules with xt matches and targets; risks/study notes: comments explicitly define host/network byte order and require zeroed padding.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_CLUSTERIP.h`
Purpose: target payload for old CLUSTERIP load-sharing target. Important symbols: hash-mode enum, node limits, `CLUSTERIP_FLAG_NEW`, `ipt_clusterip_tgt_info`. Integration role: configures multicast MAC/shared-IP clustering behavior; risks/study notes: embeds internal config pointer and fixed max local node array.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_ECN.h`
Purpose: IPv4 ECN target ABI. Important symbols: `IPT_ECN_OP_*`, `IPT_ECN_IP_MASK`, `ipt_ECN_info`. Integration role: rewrites ECN bits in IPv4/TCP headers; risks/study notes: target-side ops mirror but are distinct from match-side `xt_ecn`.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_LOG.h`
Purpose: IPv4 LOG target compatibility header. Important symbols: `IPT_LOG_*` bits and `ipt_log_info`. Integration role: old IPv4-specific include path for shared log payload. Risks/study notes: values are kept synchronized with generic logging definitions.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_REJECT.h`
Purpose: IPv4 reject target ABI. Important symbols: `enum ipt_reject_with`, `struct ipt_reject_info`. Integration role: chooses ICMP unreachable/reply or TCP reset behavior for rejected IPv4 packets; risks/study notes: enum numeric values are wire/userspace ABI.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_TTL.h`
Purpose: IPv4 TTL target ABI. Important symbols: set/inc/dec mode enum, `IPT_TTL_MAXMODE`, `ipt_TTL_info`. Integration role: rewrites outgoing TTL values; risks/study notes: one-byte mode/value payload only.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_ah.h`
Purpose: IPv4 AH match payload. Important symbols: SPI range plus invert mask definitions. Integration role: matches AH packets by SPI. Risks/study notes: extremely small protocol-specific ABI.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_ecn.h`
Purpose: compatibility wrapper mapping IPv4 ECN match names/constants to generic `xt_ecn`. Important symbols: `#define ipt_ecn_info xt_ecn_info` and enum aliases. Integration role: older iptables code can include IPv4-specific name while using generic layout; risks/study notes: real structure lives in `xt_ecn.h`.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_ttl.h`
Purpose: IPv4 TTL match ABI. Important symbols: EQ/NE/LT/GT mode enum, `ipt_ttl_info`. Integration role: filters by packet TTL value. Risks/study notes: distinct from target-side TTL rewrite header.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6.h`
Purpose: IPv6-family hook numbers and priorities. Important symbols: `NF_IP6_*` userspace hook defines and `nf_ip6_hook_priorities`. Integration role: shared ordering and hook count for ip6tables, conntrack, nat, and security paths; risks/study notes: like IPv4, priority values are ordering ABI.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6_tables.h`
Purpose: core ip6tables rule/table ABI. Important symbols: `ip6t_ip6`, flag/invert masks, `ip6t_entry`, standard/error entry initializers, control socket options, ICMPv6 match struct, `ip6t_get_target`; depends on `x_tables.h`. Integration role: canonical binary format for IPv6 tables with xt matches/targets; risks/study notes: protocol semantics are subtler because extension headers affect `proto` matching.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_HL.h`
Purpose: IPv6 hop-limit target ABI. Important symbols: set/inc/dec enum, `IP6T_HL_MAXMODE`, `ip6t_HL_info`. Integration role: rewrites IPv6 hop limit. Risks/study notes: direct IPv6 analogue of IPv4 TTL target.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_LOG.h`
Purpose: IPv6 LOG target compatibility header. Important symbols: `IP6T_LOG_*` and `ip6t_log_info`. Integration role: old IPv6-specific include name for shared logging payload. Risks/study notes: flag values intentionally parallel IPv4/generic logging.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_NPT.h`
Purpose: IPv6 NPTv6 target payload. Important symbols: `ip6t_npt_tginfo` with source/dest prefixes, lengths, checksum adjustment. Integration role: configures stateless prefix translation; risks/study notes: `adjustment` is kernel-maintained but visible in ABI layout.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_REJECT.h`
Purpose: IPv6 reject target ABI. Important symbols: `enum ip6t_reject_with`, `ip6t_reject_info`. Integration role: chooses ICMPv6 or TCP reset rejection behavior; risks/study notes: stored as `__u32`, not enum-typed field width-sensitive layout.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_ah.h`
Purpose: IPv6 AH match payload. Important symbols: SPI range, header length, reserved-field flag, invert masks. Integration role: matches IPv6 AH extension headers. Risks/study notes: `flags` and `invflags` jointly control which tests are active.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_frag.h`
Purpose: IPv6 fragment-header match ABI. Important symbols: ID range, hdrlen, flag bits (`FST`,`MF`,`NMF`), invert mask. Integration role: matches fragmentation metadata in IPv6 extension headers; risks/study notes: not all `flags` have matching invert bits.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_hl.h`
Purpose: IPv6 hop-limit match ABI. Important symbols: EQ/NE/LT/GT mode enum and `ip6t_hl_info`. Integration role: filters by hop limit; risks/study notes: separate from rewrite target header.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_ipv6header.h`
Purpose: match ABI for presence of IPv6 extension headers. Important symbols: `ip6t_ipv6header_info` and `MASK_*` bit constants. Integration role: matches packets based on which extension headers appear. Risks/study notes: compact bitfield ABI; mode semantics live in kernel/userspace tooling.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_mh.h`
Purpose: Mobility Header match payload. Important symbols: type range and invert mask. Integration role: matches IPv6 mobility headers by MH type; risks/study notes: minimal protocol-specific ABI.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_opts.h`
Purpose: IPv6 destination/hop-by-hop options match ABI. Important symbols: header length, option list array, option count, strictness flags, invert mask. Integration role: matches presence and ordering of option numbers in extension headers; risks/study notes: fixed array size (`16`) caps expression complexity.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_rt.h`
Purpose: IPv6 routing-header match ABI. Important symbols: routing type, segments-left range, flags/invert bits, address hop array. Integration role: filters routing extension headers and listed hops; risks/study notes: address list interpretation depends on strictness flags.

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_srh.h`
Purpose: Segment Routing Header match ABI, including revision 1 SID-address matching. Important symbols: extensive `IP6T_SRH_*` match/invert flags, `ip6t_srh`, `ip6t_srh1`; depends on `in6_addr`. Integration role: supports SRv6-aware firewall rules over SRH metadata and previous/next/last SIDs; risks/study notes: revision 1 greatly expands payload size and semantics.

## `sources/bpf-next/include/uapi/linux/netlink.h`
Purpose: generic netlink/socket netlink UAPI. Important symbols: netlink family numbers, `sockaddr_nl`, `nlmsghdr`, message flags/macros, `nlmsgerr` and extack attrs, socket options, mmap ring structs, `nlattr`, attribute policy enums. Integration role: foundational ABI for all netlink families in this manifest, including netfilter/nexthop/NFC; risks/study notes: alignment macros and attribute flag bits (`NLA_F_NESTED`, `NLA_F_NET_BYTEORDER`) are central parsing rules.

## `sources/bpf-next/include/uapi/linux/netlink_diag.h`
Purpose: netlink socket diagnostic ABI. Important symbols: request/response structs, ring config struct, diag attr enum, `NDIAG_SHOW_*`, `NDIAG_FLAG_*`. Integration role: userspace can dump netlink sockets and ring/membership/config state. Risks/study notes: show flags gate which attrs appear, and some bits are deprecated for userspace.

## `sources/bpf-next/include/uapi/linux/nexthop.h`
Purpose: netlink UAPI for nexthop objects and nexthop groups. Important symbols: `nhmsg`, `nexthop_grp`, weight helper, `NHA_*` top-level attrs, resilient-group/bucket/group-stats nested attr enums. Integration role: programs and dumps reusable nexthop objects, groups, blackholes, encapsulation, and hardware stats. Risks/study notes: nested attr schemas vary by object kind, and helper `nexthop_grp_weight()` shows wire encoding is stored as weight-1 split across two bytes.

## `sources/bpf-next/include/uapi/linux/nfc.h`
Purpose: generic-netlink and socket UAPI for NFC devices, targets, LLCP, secure elements, and vendor commands. Important symbols: command/attribute enums, protocol/mode masks, sockaddr structs, size limits, socket option names. Integration role: one shared contract for NFC device management, polling, SE I/O, and NFC sockets. Risks/study notes: many attrs are command-specific, and bitmask protocol IDs are separate from numeric protocol enums.

## `sources/bpf-next/include/uapi/linux/nfs.h`
Purpose: common NFS protocol constants and status codes spanning v2/v3/v4. Important symbols: program/port numbers, path/name/filehandle limits, `enum nfs_stat`, `enum nfs_ftype`. Integration role: shared base constants for client/server/userland tools and mount ABIs. Risks/study notes: status enum intentionally mixes versions; comments call out which codes belong to which protocol version.

## `sources/bpf-next/include/uapi/linux/nfs2.h`
Purpose: NFSv2-specific protocol constants and filehandle/procedure definitions. Important symbols: limits, `enum nfs2_ftype`, `struct nfs2_fh`, `NFSPROC_*`. Integration role: supports old NFSv2 mount/protocol tooling and mount ABI structs. Risks/study notes: file type numeric values differ from later NFS versions.

## `sources/bpf-next/include/uapi/linux/nfs3.h`
Purpose: NFSv3 protocol constants and procedure IDs. Important symbols: larger limits/filehandle sizes, access flags, `enum nfs3_createmode`, FS property bits, `enum nfs3_ftype`, `nfs3_time_how`, `struct nfs3_fh`, `NFS3PROC_*`. Integration role: shared reference for v3 client/server/message code and mount data. Risks/study notes: relies on `PATH_MAX`/`NAME_MAX` and preserves wire-visible numeric procedure IDs.

## `sources/bpf-next/include/uapi/linux/nfs4.h`
Purpose: large constant set for NFSv4/v4.1/v4.2 protocol features. Important symbols: sizes for bitmaps/stateids/session IDs, access/share/open/ACE flags, exchange-id/session status flags, `NFS4_MAX_OPS`, many ACL-related masks. Integration role: central symbolic vocabulary for NFSv4 state, security, ACLs, and session negotiation. Risks/study notes: mostly constants, but numeric stability is essential because these flags are protocol-level.

## `sources/bpf-next/include/uapi/linux/nfs4_mount.h`
Purpose: userspace-to-kernel mount data struct for NFSv4. Important symbols: `NFS4_MOUNT_VERSION`, `nfs_string`, `nfs4_mount_data`, `NFS4_MOUNT_*` flags. Integration role: legacy mount syscall-style ABI carrying sizing/timeouts, server address, auth flavors, and mount path. Risks/study notes: comments explicitly forbid field reordering/deletion.

## `sources/bpf-next/include/uapi/linux/nfs_fs.h`
Purpose: NFS filesystem defaults and debugging flags. Important symbols: default UDP/TCP timeouts/retrans, attribute-cache defaults, flush strategy constants, `NFSDBG_*`. Integration role: shared userspace/kernel constants for mount defaults, writeback semantics, and debug controls. Risks/study notes: uses `HZ` from included kernel headers indirectly; consumers need matching kernel definitions.

## `sources/bpf-next/include/uapi/linux/nfs_idmap.h`
Purpose: userspace idmapper message ABI for UID/GID ↔ name conversion. Important symbols: name size, type/conversion/status constants, `struct idmap_msg`. Integration role: rpc.idmapd-like components exchange fixed-format requests/results with kernel. Risks/study notes: status is bitwise and message payload is a single fixed-size name buffer.

## `sources/bpf-next/include/uapi/linux/nfs_mount.h`
Purpose: legacy NFSv2/v3 mount data ABI. Important symbols: `NFS_MOUNT_VERSION`, `nfs_mount_data`, many `NFS_MOUNT_*` flags, includes of `nfs2.h`/`nfs3.h` for filehandle structs. Integration role: mount helpers pass server/socket/rootfh/tuning/security data into kernel. Risks/study notes: explicit compatibility warning means field order and version gating are part of the ABI contract.

## `sources/bpf-next/include/uapi/linux/nfsacl.h`
Purpose: NFS ACL RPC program/procedure constants. Important symbols: `NFS_ACL_PROGRAM`, `ACLPROC2_*`, `ACLPROC3_*`, ACL mode flags and `NFS_ACL_DEFAULT`. Integration role: userspace/kernel ACL tooling can refer to RPC and flag values consistently. Risks/study notes: strictly constant definitions, but version split between v2/v3 is important.

## `sources/bpf-next/include/uapi/linux/nfsd/cld.h`
Purpose: upcall message ABI between kernel nfsd and `nfsdcld` client-tracking daemon. Important symbols: upcall version, `cld_command`, packed `cld_name`, `cld_princhash`, `cld_clntinfo`, `cld_msg{,_v2,_hdr}`. Integration role: kernel asks userspace to create/remove/check client records and manage grace periods. Risks/study notes: packed structs and versioned unions are wire ABI; v2 extends messages with Kerberos principal hash.

## `sources/bpf-next/include/uapi/linux/nfsd/debug.h`
Purpose: nfsd debug flag definitions. Important symbols: `NFSDDBG_*`, `NFSDDBG_ALL`, `NFSDDBG_NOCHANGE`; depends on generic sunrpc debug header. Integration role: shared flag values for turning on per-area server debugging. Risks/study notes: pure constants but externally visible through debug knobs.

## `sources/bpf-next/include/uapi/linux/nfsd/export.h`
Purpose: public export-flag ABI for nfsd exports. Important symbols: client ID/key maxima, `NFSEXP_*` flags, `NFSEXP_ALLFLAGS`, `NFSEXP_SECINFO_FLAGS`, transport security policy bits. Integration role: export configuration userspace and kernel agree on squashing, subtree, v4root, pNFS, TLS policy semantics. Risks/study notes: comments require parallel updates in kernel export flag string tables.

## `sources/bpf-next/include/uapi/linux/nfsd/stats.h`
Purpose: tiny nfsd stats-related UAPI header. Important symbols: `NFSD_USAGE_WRAP`; dependency on `linux/nfs4.h` is only for broader nfsd context. Integration role: documents wrap interval for thread usage accounting. Risks/study notes: minimal surface, but consumers should treat wrap behavior as fixed ABI.
