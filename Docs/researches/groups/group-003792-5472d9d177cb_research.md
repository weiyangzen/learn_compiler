## `sources/bpf-next/include/linux/netfilter/nf_conntrack_pptp.h`
- Purpose: private conntrack/NAT definitions for PPTP control-plane parsing plus GRE call-ID tracking.
- Key symbols: `pptp_ctrlsess_state`, `pptp_ctrlcall_state`, `nf_ct_pptp_master`, `nf_nat_pptp`, full PPTP control message structs, `union pptp_ctrl_union`, `nf_nat_pptp_hook`.
- Dependencies/integration: ties conntrack state to GRE via `nf_ct_gre_keymap *keymap[IP_CT_DIR_MAX]`; NAT helpers patch control packets through outbound/inbound hook callbacks and expectation helpers.
- Risks/study notes: layout and endianness matter (`__be16/__be32` mixed with host-order fields); message coverage is fixed by `PPTP_MSG_MAX`; this header is protocol ABI for in-kernel helpers, not uapi.

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_proto_gre.h`
- Purpose: declares GRE conntrack timeout config and tuple-to-key mapping support.
- Key symbols: `nf_ct_gre`, `nf_ct_gre_keymap`, `nf_ct_gre_keymap_add()`, `nf_ct_gre_keymap_destroy()`, `gre_pkt_to_tuple()`.
- Dependencies/integration: used by PPTP and GRE conntrack code to correlate original/reply tuples and parse GRE keys from `sk_buff`.
- Risks/study notes: keymap lifetime is RCU/list-based, so callers must respect teardown ordering and tuple ownership.

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_sane.h`
- Purpose: minimal helper-state definition for SANE scanner protocol tracking.
- Key symbols: `SANE_PORT`, `sane_state`, `nf_ct_sane_master`.
- Dependencies/integration: expected to be embedded once per master conntrack entry by the SANE helper.
- Risks/study notes: state machine is intentionally tiny; any behavior detail must live in the implementation, not this header.

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_sctp.h`
- Purpose: per-connection SCTP state tracked by conntrack.
- Key symbols: `ip_ct_sctp` with `state`, per-direction `vtag[]`, `init[]`, `last_dir`, `flags`.
- Dependencies/integration: imports `enum sctp_conntrack` from uapi and uses `IP_CT_DIR_MAX` direction indexing.
- Risks/study notes: verification tag handling is central; incorrect direction bookkeeping would break association tracking and multihoming-related logic.

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_sip.h`
- Purpose: shared SIP/SDP conntrack helper declarations plus NAT rewrite hook surface.
- Key symbols: `nf_ct_sip_master`, expectation classes, `sdp_media_type`, `sip_handler`, `sip_header`, header enums, `nf_nat_sip_hooks`, `ct_sip_*` parsers.
- Dependencies/integration: SIP helper parses requests/headers/SDP and hands NAT-sensitive edits to `nf_nat_sip_hooks`; media expectations feed RTP/RTCP conntrack expectations.
- Risks/study notes: parser APIs expose offsets/lengths into packet payloads, so bounds correctness is critical; typo-like parameter `matchen` in `ct_sip_parse_numerical_param()` is part of the declared interface here.

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_snmp.h`
- Purpose: declares SNMP NAT helper hook indirection.
- Key symbols: `nf_nat_snmp_hook_fn`, `nf_nat_snmp_hook`.
- Dependencies/integration: conntrack/SNMP helper can call an RCU-protected NAT function if a NAT module is loaded.
- Risks/study notes: only the hook contract is here; callers must handle `NULL` hook and RCU access correctly.

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_tcp.h`
- Purpose: internal TCP conntrack state representation.
- Key symbols: `ip_ct_tcp_state` sequence/window tracker fields, `ip_ct_tcp` with per-direction `seen[2]`, FSM state, retransmission and last-packet cache.
- Dependencies/integration: imports public `tcp_conntrack` enum from uapi; used by conntrack TCP validator/FSM.
- Risks/study notes: this is heavily sequence-number sensitive; fields like `td_end`, `td_maxend`, `last_seq`, `last_ack` are the core anti-desync state.

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_tftp.h`
- Purpose: TFTP helper and NAT hook declarations.
- Key symbols: `TFTP_PORT`, `tftphdr`, opcode constants, `nf_nat_tftp_hook_fn`, `nf_nat_tftp_hook`.
- Dependencies/integration: helper creates expectations for data ports and lets NAT helper adjust request handling.
- Risks/study notes: TFTP is lockstep and UDP-based, so expectation correctness is the main integration concern.

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_zones_common.h`
- Purpose: common zone identifier structure and flags for conntrack zoning.
- Key symbols: `NF_CT_DEFAULT_ZONE_ID`, direction masks, `NF_CT_FLAG_MARK`, `nf_conntrack_zone`, `nf_ct_zone_dflt`.
- Dependencies/integration: reused by conntrack tuple/common code and zone-aware rule paths.
- Risks/study notes: `dir` is a bitmask over original/reply directions, not an enum value; `flags` currently only exposes mark semantics here.

## `sources/bpf-next/include/linux/netfilter/nfnetlink.h`
- Purpose: kernel-side nfnetlink subsystem registration and message helper API.
- Key symbols: `nfnl_info`, `nfnl_callback`, `nfnetlink_subsystem`, send/unicast/broadcast helpers, `nfnl_msg_type()`, `nfnl_msg_put()`, subsystem locking APIs.
- Dependencies/integration: sits on top of generic netlink/netlink headers and organizes per-subsystem callback tables with mutex/RCU/batch semantics.
- Risks/study notes: callback `type` controls locking model; commit/abort hooks imply transactional batching; lockdep helper is a stub outside `CONFIG_PROVE_LOCKING`.

## `sources/bpf-next/include/linux/netfilter/nfnetlink_acct.h`
- Purpose: accounting object lookup/update API for nfnetlink accounting.
- Key symbols: quota state enum values, opaque `nf_acct`, `nfnl_acct_find_get()`, `nfnl_acct_put()`, `nfnl_acct_update()`, `nfnl_acct_overquota()`.
- Dependencies/integration: intended for packet path users that attach/update named accounting objects per netns.
- Risks/study notes: refcounted object lifecycle is explicit through find/get and put.

## `sources/bpf-next/include/linux/netfilter/nfnetlink_osf.h`
- Purpose: OS fingerprinting data structures and matcher entry points.
- Key symbols: `osf_fmatch_states`, global `nf_osf_fingers[2]`, `nf_osf_finger`, `nf_osf_data`, `nf_osf_match()`, `nf_osf_find()`.
- Dependencies/integration: depends on uapi fingerprint description types and sk_buff/net_device context from packet path.
- Risks/study notes: global finger lists are externally visible here; matching outcome distinguishes header match vs option mismatch.

## `sources/bpf-next/include/linux/netfilter/x_tables.h`
- Purpose: core iptables/x_tables extension framework declarations for matches, targets, tables, counters, compat conversion, and per-CPU recursion control.
- Key symbols: `xt_action_param`, `xt_match`, `xt_target`, `xt_table`, `xt_table_info`, registration/find APIs, `xt_write_recseq_begin/end()`, counter helpers, compat structs/APIs.
- Dependencies/integration: central glue for IPv4/IPv6/ARP bridge tables; table backends call these helpers to register extensions and execute rules.
- Risks/study notes: memory layout fields like `matchsize/usersize/compatsize` are ABI-sensitive; recursion seqcount and `xt_tee_enabled` are performance-critical; interface-name compare helper assumes aligned fixed-size `IFNAMSIZ`.

## `sources/bpf-next/include/linux/netfilter_arp/arp_tables.h`
- Purpose: ARP table backend types and helpers built on x_tables.
- Key symbols: `arpt_standard`, `arpt_error`, init macros, table register/unregister APIs, `arpt_do_table()`, compat entry helper.
- Dependencies/integration: embeds `arpt_entry` plus xt standard/error targets; backend mirrors `ip_tables` structure but for ARP hooks.
- Risks/study notes: entry/target offsets are structural contract fields; compat layout differs for 32-bit tasks.

## `sources/bpf-next/include/linux/netfilter_bridge.h`
- Purpose: bridge-netfilter bridge-specific metadata accessors and fragmentation support glue.
- Key symbols: `nf_bridge_frag_data`, `br_handle_frame_finish()`, `br_drop_fake_rtable()`, `nf_bridge_info_*` accessors, `nf_bridge_in_prerouting()`.
- Dependencies/integration: conditionally compiled behind `CONFIG_BRIDGE_NETFILTER`; accesses skb extension `SKB_EXT_BRIDGE_NF`.
- Risks/study notes: most helpers become no-ops/stubs when bridge netfilter is disabled, so callers must tolerate absent metadata.

## `sources/bpf-next/include/linux/netfilter_bridge/ebtables.h`
- Purpose: ebtables bridge firewall framework declarations.
- Key symbols: `ebt_match`, `ebt_watcher`, `ebt_target`, `ebt_chainstack`, `ebt_table_info`, `ebt_table`, registration APIs, `ebt_do_table()`.
- Dependencies/integration: bridge analogue to x_tables but with separate hook signatures using `in/out` net devices and bridge hooks.
- Risks/study notes: base-chain detection is encoded by an extra bit in `hook_mask`; `ebt_invalid_target()` validates negative standard verdict space.

## `sources/bpf-next/include/linux/netfilter_defs.h`
- Purpose: tiny shared core constants for netfilter hook counts.
- Key symbols: `NF_ARP_NUMHOOKS`, `NF_MAX_HOOKS`.
- Dependencies/integration: aliases `NF_MAX_HOOKS` to IPv4/INET hook count from uapi.
- Risks/study notes: minimal wrapper; hook-count assumptions elsewhere derive from these values.

## `sources/bpf-next/include/linux/netfilter_ipv4.h`
- Purpose: IPv4-specific netfilter routing and checksum helpers.
- Key symbols: `ip_rt_info`, `ip_route_me_harder()`, `nf_ip_checksum()`, `nf_ip_route()`.
- Dependencies/integration: used by IPv4 targets/helpers that need reroute-after-modify or packet checksum validation.
- Risks/study notes: under `!CONFIG_INET`, helpers return stub values like `0` or `-EOPNOTSUPP`, so callers must branch safely.

## `sources/bpf-next/include/linux/netfilter_ipv4/ip_tables.h`
- Purpose: IPv4 iptables backend declarations.
- Key symbols: `ipt_register_table()`, unregister helpers, `ipt_standard`, `ipt_error`, init macros, `ipt_do_table()`, compat entry helper.
- Dependencies/integration: wraps x_tables for IPv4 rule tables and execution.
- Risks/study notes: like ARP/IPv6 variants, target and next offsets are structural invariants for rule blob parsing.

## `sources/bpf-next/include/linux/netfilter_ipv6.h`
- Purpose: IPv6-specific netfilter helpers for extension-header detection, routing, fragmentation, checksums, and SYN-cookie hooks.
- Key symbols: `nf_ip6_ext_hdr()`, `ip6_rt_info`, `nf_ipv6_chk_addr()`, `nf_ip6_route()`, `nf_br_ip6_fragment()`, `nf_ip6_route_me_harder()`, cookie helpers, `nf_ip6_checksum()`.
- Dependencies/integration: conditionally layered over `CONFIG_NETFILTER` and `CONFIG_IPV6`, with bridge fragmentation using `nf_bridge_frag_data`.
- Risks/study notes: many helpers compile to failure stubs when IPv6 is disabled; extension-header classification is hard-coded and security-sensitive.

## `sources/bpf-next/include/linux/netfilter_ipv6/ip6_tables.h`
- Purpose: IPv6 iptables backend declarations.
- Key symbols: `ip6t_alloc_initial_table()`, `ip6t_register_table()`, unregister helpers, `ip6t_do_table()`, `compat_ip6t_entry`.
- Dependencies/integration: IPv6 peer of `ip_tables.h`, sharing xtables backend concepts.
- Risks/study notes: compat entry layout must match userspace/kernel translation code.

## `sources/bpf-next/include/linux/netfilter_netdev.h`
- Purpose: ingress/egress netdevice hook execution helpers for netfilter.
- Key symbols: `nf_hook_ingress_active()`, `nf_hook_ingress()`, `nf_hook_egress_active()`, `nf_hook_egress()`, `nf_skip_egress()`, `nf_hook_netdev_init()`.
- Dependencies/integration: uses per-device hook heads and `nf_hook_slow()` with `nf_hook_state_init()`; gated by `CONFIG_NETFILTER_INGRESS/EGRESS`.
- Risks/study notes: return conventions are subtle (`-1` for ingress consumed/accepted handoff, `NULL` skb on egress consume/drop); RCU locking requirements are explicit.

## `sources/bpf-next/include/linux/netfs.h`
- Purpose: generic network-filesystem helper library API for buffered/unbuffered I/O, cache integration, and request orchestration.
- Key symbols: `netfs_inode`, `netfs_group`, `netfs_folio`, `netfs_io_stream`, `netfs_cache_resources`, `netfs_io_subrequest`, `netfs_io_request`, `netfs_request_ops`, `netfs_cache_ops`, high-level read/write/address-space APIs.
- Dependencies/integration: plugs filesystem-specific ops into common request splitting/collection and optional fscache; exposes inline inode helpers and lifecycle APIs.
- Risks/study notes: many flags encode state machines on requests/subrequests; this is concurrency-heavy with workqueues, refcounts, waitqueues, and folio-private tagging; deprecated paths (`PG_private_2`, `folio_start_private_2`) still exist.

## `sources/bpf-next/include/linux/netlink.h`
- Purpose: core kernel netlink API, skb control block metadata, extack reporting, dump helpers, capability checks, and socket creation/send paths.
- Key symbols: `netlink_skb_parms`, `NETLINK_CB`, `netlink_kernel_cfg`, `netlink_ext_ack` plus `NL_SET_ERR_*` macros, broadcast/unicast APIs, `netlink_callback`, `netlink_dump_control`, tap registration.
- Dependencies/integration: foundational header used by nfnetlink and many other kernel netlink families.
- Risks/study notes: extack macros intentionally preserve static strings and small formatted buffers; `netlink_skb_clone()` carries destructor for vmalloc-backed heads; dump context now prefers `ctx` over deprecated `args`.

## `sources/bpf-next/include/linux/netpoll.h`
- Purpose: low-level polling/network-console style emergency networking support.
- Key symbols: `netpoll`, `netpoll_info`, setup/cleanup/send APIs, `netpoll_poll_lock/unlock()`, `netpoll_tx_running()`.
- Dependencies/integration: integrates with netdevice/NAPI paths and optional `CONFIG_NETPOLL`.
- Risks/study notes: designed for irq-disabled and crash/debug contexts; lock helpers spin on `napi->poll_owner`, so misuse can deadlock in sensitive contexts.

## `sources/bpf-next/include/linux/nfs.h`
- Purpose: core kernel-side NFS protocol constants and filehandle helpers shared across versions.
- Key symbols: `NFS_LOCALIO_PROGRAM`, `nfs_fh`, `nfs_compare_fh()`, `nfs_copy_fh()`, `nfs3_stable_how`, `nfs_fhandle_hash()`.
- Dependencies/integration: builds on sunrpc and uapi NFS definitions; localio program numbers are explicitly non-uapi/private.
- Risks/study notes: `nfs_compare_fh()` returns zero on equality, matching `memcmp` style; hash helper intentionally matches Wireshark CRC convention.

## `sources/bpf-next/include/linux/nfs3.h`
- Purpose: tiny NFSv3-specific kernel supplement over uapi definitions.
- Key symbols: `NFS3_POST_OP_ATTR_WORDS`.
- Dependencies/integration: used by XDR/decoder code sizing post-op attribute payloads.
- Risks/study notes: purely a sizing constant; behavior lives elsewhere.

## `sources/bpf-next/include/linux/nfs4.h`
- Purpose: large kernel-side NFSv4/v4.1/v4.2 protocol constant/type catalog.
- Key symbols: ACL structs, `nfs4_stateid`, op enums, status enums, attribute-number enums/bit helpers, session/layout/pNFS enums, callback op enums, helper `seqid_mutating_err()`.
- Dependencies/integration: underpins NFS client/server XDR, state management, ACLs, labels, pNFS, xattrs, and callback handling.
- Risks/study notes: this header is dense and version-layered; attribute bit helpers encode 32-bit word packing rules; correctness of numeric op/status constants is protocol-critical.

## `sources/bpf-next/include/linux/nfs_common.h`
- Purpose: common client/server error translation API.
- Key symbols: `nfs_stat_to_errno()`, `nfs4_stat_to_errno()`, `nfs_localio_errno_to_nfs4_stat()`.
- Dependencies/integration: bridges protocol status codes to Linux errno space and back for localio.
- Risks/study notes: only declarations; semantics matter for user-visible error propagation.

## `sources/bpf-next/include/linux/nfs_fs.h`
- Purpose: main in-kernel NFS client inode/open-context API and state definitions.
- Key symbols: `nfs_access_entry`, `nfs_lock_context`, `nfs_file_localio`, `nfs_open_context`, `nfs_open_dir_context`, `nfs_inode`, cache-validity and flag bits, `NFS_I/NFS_SERVER/NFS_PROTO` helpers, extensive client operation declarations.
- Dependencies/integration: central client header tying VFS inode state, RPC ops, delegations, pNFS, writeback, netfs integration, localio, and directory/open context management together.
- Risks/study notes: `struct nfs_inode` overlays `struct inode` and optionally `struct netfs_inode`; many cache invalidation bits are separate from state flags; inline revalidation helpers mutate shared state under inode lock.

## `sources/bpf-next/include/linux/nfs_fs_i.h`
- Purpose: lock-owner info structs attached to file locks.
- Key symbols: `nfs_lock_info`, `nfs4_lock_info`.
- Dependencies/integration: used by file-locking paths to associate POSIX/NLM/NFSv4 ownership state.
- Risks/study notes: intentionally small adapter structs; details live in lock-state implementation.

## `sources/bpf-next/include/linux/nfs_fs_sb.h`
- Purpose: NFS client and server-per-mount core state structures.
- Key symbols: `nfs_client`, `nfs_server`, numerous client/server flag bits, capability bits, session/state-protection fields, mount options, stats and delegation lists.
- Dependencies/integration: shared backbone for superblock state, RPC clients, NFSv4 sessions, migration, pNFS, FSCACHE, localio, and mount option policy.
- Risks/study notes: very stateful and config-conditional; many bitfields are internal-only mount behavior flags, distinct from uapi mount flags; locking expectations are noted only sparsely here.

## `sources/bpf-next/include/linux/nfs_iostat.h`
- Purpose: user-visible enum definitions for per-mount NFS statistics.
- Key symbols: `NFS_IOSTAT_VERS`, byte counter enum, event counter enum.
- Dependencies/integration: consumed by client stats export paths and monitoring tools.
- Risks/study notes: comments define exact semantics; enum order is effectively ABI for exported stats arrays.

## `sources/bpf-next/include/linux/nfs_page.h`
- Purpose: NFS page/folio request wrapper and pageio aggregation framework.
- Key symbols: `nfs_page`, page flag enum, `nfs_pageio_ops`, `nfs_rw_ops`, `nfs_pgio_mirror`, `nfs_pageio_descriptor`, creation/add/complete APIs, inline request/list helpers.
- Dependencies/integration: sits between VFS pagecache/folio handling and NFS RPC read/write/commit engines, including pNFS mirror support.
- Risks/study notes: page-group locking and request list manipulation are central; `PG_FOLIO` gates whether `wb_page` or `wb_folio` is valid.

## `sources/bpf-next/include/linux/nfs_ssc.h`
- Purpose: server-side copy (SSC) cross-module registration hooks between NFS client and nfsd.
- Key symbols: `nfs4_ssc_client_ops`, `nfs_ssc_client_ops`, `nfs_ssc_client_ops_tbl`, register/unregister APIs, `nfs42_ssc_open/close()`, `nfsd4_ssc_umount_item`.
- Dependencies/integration: bridges NFSv4.2 inter-server copy support and superblock deactivation callbacks.
- Risks/study notes: header lacks a normal include guard in the snippet, so multiple inclusion relies on included headers or build discipline; inline helpers return `ERR_PTR(-EIO)` when ops are absent.

## `sources/bpf-next/include/linux/nfs_xdr.h`
- Purpose: major NFS client/server XDR-facing struct and RPC operation declaration header.
- Key symbols: `nfs_fattr`, `nfs_fsinfo`, `nfs_fsstat`, huge families of RPC arg/result structs for v2/v3/v4/v4.2, `nfs_pgio_header`, `nfs_commit_data`, `nfs_rpc_ops`, XDR helpers.
- Dependencies/integration: ties together protocol versions, RPC marshaling, pNFS, ACL/xattr/layout/copy ops, page I/O, and server capability discovery.
- Risks/study notes: this is one of the most ABI-sensitive internal headers; many structs embed wire-format assumptions, version-specific conditionals, and callback hooks that must match XDR encoders/decoders exactly.

## `sources/bpf-next/include/linux/nfsacl.h`
- Purpose: NFS ACL encode/decode helpers and sizing limits.
- Key symbols: `NFS_ACL_MAX_ENTRIES`, `NFSACL_MAXWORDS`, `NFSACL_MAXPAGES`, inline `nfsacl_size()`, encode/decode APIs.
- Dependencies/integration: sits between POSIX ACLs and XDR transport for NFS ACL procedures.
- Risks/study notes: sizing macros are important for buffer/page allocation; inline size computation uses conservative minima for ACL entry counts.

## `sources/bpf-next/include/linux/nfslocalio.h`
- Purpose: client/server local-I/O acceleration interface for NFS when server is local.
- Key symbols: `nfs_uuid_t`, UUID probe/lifecycle APIs, client enable/disable/invalidate APIs, `nfsd_localio_operations`, `nfs_open_local_fh()`, inline put helpers.
- Dependencies/integration: compiled only with `CONFIG_NFS_LOCALIO`; bridges NFS client, nfsd, auth domains, net namespaces, and local file handles.
- Risks/study notes: RCU and module lifetime are explicitly relevant; helpers document shutdown races around `nfsd_net_put()` and local file teardown.

## `sources/bpf-next/include/linux/nitro_enclaves.h`
- Purpose: thin kernel wrapper around Nitro Enclaves uapi.
- Key symbols: only includes `<uapi/linux/nitro_enclaves.h>`.
- Dependencies/integration: no extra kernel-private types here.
- Risks/study notes: effectively a pass-through include.

## `sources/bpf-next/include/linux/nl802154.h`
- Purpose: kernel-side netlink attribute/command definitions for IEEE 802.15.4 MAC management.
- Key symbols: attribute enum, `IEEE802154_ATTR_MAX`, `ieee802154_policy[]`, command enum, device-type enum, multicast family names.
- Dependencies/integration: uses generic netlink attribute parsing policy and drives 802.15.4 control-plane netlink families.
- Risks/study notes: enum ordering is interface-critical; comments define request/confirm and indication/response pairing.

## `sources/bpf-next/include/linux/nls.h`
- Purpose: native language support charset conversion framework.
- Key symbols: `wchar_t`/`unicode_t`, `nls_table`, UTF-8/UTF-16 conversion APIs, `register_nls`, `nls_tolower/toupper`, `nls_nullsize()`.
- Dependencies/integration: used by filesystems and charset modules to convert filenames/text.
- Risks/study notes: kernel `wchar_t` is explicitly 16-bit plane-0 only here; full Unicode requires `unicode_t`.

## `sources/bpf-next/include/linux/nmi.h`
- Purpose: watchdog/lockup-detector and NMI backtrace control surface.
- Key symbols: lockup init/touch APIs, watchdog state bits, hardlockup perf/hrtimer helpers, `touch_nmi_watchdog()`, backtrace trigger helpers.
- Dependencies/integration: heavily config-conditional and partly arch-supplied via `asm/nmi.h`.
- Risks/study notes: many APIs degrade to stubs depending on config; note the typo-preserved `WATCHDOG_SOFTOCKUP_ENABLED` naming in macros.

## `sources/bpf-next/include/linux/node.h`
- Purpose: NUMA node device/topology representation and node performance/cache metadata API.
- Key symbols: `access_coordinate`, `node_cache_attrs`, `node`, node hotplug notification APIs, register/unregister helpers, `to_node()`.
- Dependencies/integration: used by driver core/system device code and NUMA/hmem reporting.
- Risks/study notes: most topology/perf reporting becomes stubs without relevant configs; hotplug notifier semantics are part of node lifecycle.

## `sources/bpf-next/include/linux/nodemask.h`
- Purpose: bitmap-based nodemask API for representing sets of NUMA nodes.
- Key symbols: node set/clear/test macros, logical operations, iteration macros, parse/remap helpers, node-state enums/maps, scratch allocation helpers.
- Dependencies/integration: built on generic bitmap ops and `nodemask_t` from `nodemask_types.h`; foundational for NUMA policy and topology code.
- Risks/study notes: macro-heavy API hides inline bitmap calls; behavior bifurcates sharply for `MAX_NUMNODES == 1`; node-state maps are global shared state.

## `sources/bpf-next/include/linux/nodemask_types.h`
- Purpose: base nodemask type and node-count constants.
- Key symbols: `NODES_SHIFT`, `MAX_NUMNODES`, `NUMA_NO_NODE`, `nodemask_t`.
- Dependencies/integration: included by higher-level nodemask APIs.
- Risks/study notes: `MAX_NUMNODES` is compile-time fixed as `1 << NODES_SHIFT`, so large shifts directly inflate bitmap footprint.

## `sources/bpf-next/include/linux/nospec.h`
- Purpose: generic speculation-mitigation helpers for bounds-checked indexing and per-task spec-control hooks.
- Key symbols: `barrier_nospec`, `array_index_mask_nospec()`, `array_index_nospec()`, `arch_prctl_spec_ctrl_get/set()`, `arch_seccomp_spec_mitigate()`.
- Dependencies/integration: depends on arch barriers and is used in code paths hardening array indexing against speculative out-of-bounds access.
- Risks/study notes: helpers rely on compiler barriers and bit tricks, not runtime branches; callers must still perform the architectural bounds check before `array_index_nospec()`.
