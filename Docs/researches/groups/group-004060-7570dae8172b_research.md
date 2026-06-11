## `sources/bpf-next/net/ethtool/pse-pd.c`
- Purpose: implements ethtool netlink GET/SET support for PSE/PD state, plus a multicast notification helper for PSE events.
- Important symbols: `pse_prepare_data()`, `pse_reply_size()`, `pse_fill_reply()`, `ethnl_set_pse()`, `ethnl_pse_request_ops`, `ethnl_pse_send_ntf()`. Reply state lives in `struct pse_reply_data` with `struct ethtool_pse_control_status`.
- Dependencies/integration: depends on PHY resolution via `ethnl_req_get_phydev()`, generic ethtool netlink helpers from `common.h`/`netlink.h`, and PSE core callbacks such as `pse_ethtool_get_status()`, `pse_ethtool_set_prio()`, `pse_ethtool_set_pw_limit()`, `pse_ethtool_set_config()`.
- Risks/study notes: GET zeroes `status` before driver fill, then selectively serializes only positive/nonzero fields. `c33_pw_limit_ranges` is heap-backed and explicitly freed in `pse_cleanup_data()`. SET validation is capability-driven (`pse_has_podl()`, `pse_has_c33()`), so feature exposure is entirely backend-dependent.

## `sources/bpf-next/net/ethtool/rings.c`
- Purpose: exposes ring parameter query/update through ethtool netlink, including newer kernel ring settings such as RX buffer length, TCP data split, CQE size, push mode, and HDS threshold.
- Important symbols: `rings_prepare_data()`, `rings_fill_reply()`, `ethnl_set_rings_validate()`, `ethnl_set_rings()`, `ethnl_rings_request_ops`. State is split between legacy `struct ethtool_ringparam` and `struct kernel_ethtool_ringparam`.
- Dependencies/integration: uses `dev->ethtool_ops->{get,set}_ringparam`, `supported_ring_params` feature bits, XDP check `dev_xdp_sb_prog_count()`, and device config staging via `dev->cfg` / `dev->cfg_pending`.
- Risks/study notes: SET path enforces multiple cross-feature invariants, especially around `tcp_data_split` vs single-buffer XDP and memory-provider mode. Size checks compare requested values against driver-reported maxima before calling `set_ringparam()`. Reply emission always includes boolean push flags, but other attributes are conditional.

## `sources/bpf-next/net/ethtool/rss.c`
- Purpose: full ethtool netlink implementation for RSS query/set/create/delete, including global RSS config, per-context RSS config, indirection tables, hash keys/functions, input transforms, and per-flow hash-field settings.
- Important symbols: `struct rss_req_info`, `struct rss_reply_data`, `rss_prepare_*()`, `ethnl_rss_set_validate()`, `ethnl_rss_set()`, `ethnl_rss_create_doit()`, `ethnl_rss_delete_doit()`, `ethtool_rss_notify()`. `ethtool_rxfh_ft_nl2ioctl[]` maps netlink flow attrs to ioctl-era flow IDs.
- Dependencies/integration: heavily coupled to `ethtool_ops` RSS hooks (`get_rxfh`, `set_rxfh`, `create_rxfh_context`, `modify_rxfh_context`, `remove_rxfh_context`, `get/set_rxfh_fields`), `dev->ethtool->rss_lock`, and the `rss_ctx` xarray.
- Risks/study notes: memory management is nontrivial because indirection table and key buffers are dynamically allocated in multiple paths and must be freed on every exit path. Per-context support is feature-gated separately for keys and flow fields. Symmetric input transform requires compatible existing or requested hash-field layouts. Context create path allocates an ID in xarray before calling the driver and rolls it back on failure.

## `sources/bpf-next/net/ethtool/stats.c`
- Purpose: serves standardized ethtool statistics groups over netlink and provides helper aggregators for EMAC/PMAC split MAC-layer stats.
- Important symbols: `stats_parse_request()`, `stats_prepare_data()`, `stats_fill_reply()`, name tables such as `stats_std_names`, `stats_eth_mac_names`, and aggregation helpers like `ethtool_aggregate_mac_stats()`.
- Dependencies/integration: uses bitset parsing helpers, PHY helpers (`phy_ethtool_get_phy_stats()`), optional driver callbacks (`get_eth_phy_stats`, `get_eth_mac_stats`, `get_eth_ctrl_stats`, `get_rmon_stats`), and RMON histogram metadata via `struct ethtool_rmon_hist_range`.
- Risks/study notes: all stats structures are prefilled with `0xff` (`ETHTOOL_STAT_NOT_SET`) so unset counters are silently omitted from replies. Aggregate-source validation rejects PMAC/EMAC requests unless MAC Merge is supported. Histogram output depends on both value array and `rmon_ranges` being present and internally consistent.

## `sources/bpf-next/net/ethtool/strset.c`
- Purpose: implements ethtool string-set enumeration, both globally defined sets and per-device dynamic sets, with an optional counts-only mode.
- Important symbols: `info_template[]`, `strset_parse_request()`, `strset_prepare_set()`, `strset_fill_set()`, `ethnl_strset_request_ops`. `struct strset_info` tracks whether strings are per-device and whether they must be freed.
- Dependencies/integration: draws static strings from many exported arrays (`netdev_features_strings`, `rss_hash_func_strings`, stats name arrays, timestamping names) and dynamic strings from `ethtool_ops->{get_sset_count,get_strings}` or PHY-specific `ethtool_phy_ops`.
- Risks/study notes: request filtering uses a 32-bit bitmask, guarded by `BUILD_BUG_ON(ETH_SS_COUNT >= 32)`. `allow_nodev_do = true` enables device-less requests, but per-device set IDs are rejected without a device. Cleanup is required because dynamic string arrays are heap-allocated per included set.

## `sources/bpf-next/net/ethtool/ts.h`
- Purpose: small shared header for timestamp-provider netlink parsing.
- Important symbols: `ethnl_ts_hwtst_prov_policy[]`, `ts_parse_hwtst_provider()`.
- Dependencies/integration: shared by `tsconfig.c` and `tsinfo.c`; policy validates provider `INDEX` and bounded `QUALIFIER`.
- Risks/study notes: this file is ABI-adjacent because the attribute bounds are tied directly to `ETHTOOL_A_TS_HWTSTAMP_PROVIDER_*` and `HWTSTAMP_PROVIDER_QUALIFIER_CNT`.

## `sources/bpf-next/net/ethtool/tsconfig.c`
- Purpose: exposes current hardware timestamp configuration and allows userspace to switch timestamp provider and active hwtstamp settings.
- Important symbols: `tsconfig_prepare_data()`, `tsconfig_fill_reply()`, `ethnl_set_tsconfig()`, `tsconfig_set_hwprov_from_desc()`, `ethnl_tsconfig_request_ops`.
- Dependencies/integration: depends on `ndo_hwtstamp_get/set`, phylib-aware wrappers `dev_get_hwtstamp_phylib()` / `dev_set_hwtstamp_phylib()`, provider resolution helpers, and bitset encoding for tx types / rx filters / flags.
- Risks/study notes: provider switch and config change are separated; changing provider first disables the existing source with a zero config before replacing `dev->hwprov`. TX type and RX filter requests must resolve to exactly one bit. If post-set readback fails, the code reports an extack but still treats the set as successful unless the error is not `-EOPNOTSUPP`.

## `sources/bpf-next/net/ethtool/tsinfo.c`
- Purpose: reports timestamping capabilities, optionally with stats, and supports dump iteration across netdev and PHY-linked timestamp providers.
- Important symbols: `tsinfo_parse_request()`, `tsinfo_prepare_data()`, `tsinfo_fill_reply()`, dump helpers `ethnl_tsinfo_dumpit/start/done()`, and shared parser `ts_parse_hwtst_provider()`.
- Dependencies/integration: uses `__ethtool_get_ts_info()`, `ethtool_get_ts_info_by_phc()`, PHY topology helpers, driver `get_ts_info` / `get_ts_stats`, and generic dump infra.
- Risks/study notes: dump mode walks multiple logical providers per netdev: all supported netdev qualifiers first, then PHY providers from link topology. Reply builder conditionally exposes provider/source/phyindex based on `phc_index` and `phc_source`. Stats are only populated when `ETHTOOL_FLAG_STATS` is set.

## `sources/bpf-next/net/ethtool/tunnels.c`
- Purpose: serves UDP tunnel offload table information for devices through ethtool netlink, including static IANA VXLAN exposure.
- Important symbols: `ethnl_tunnel_info_reply_size()`, `ethnl_tunnel_info_fill_reply()`, `ethnl_tunnel_info_doit()`, dump helpers, and the `static_assert` mappings between ethtool tunnel type enum values and kernel `UDP_TUNNEL_TYPE_*` bit positions.
- Dependencies/integration: uses `struct udp_tunnel_nic_info`, `udp_tunnel_nic_dump_size()`, `udp_tunnel_nic_dump_write()`, ethtool bitset helpers, and VXLAN constants.
- Risks/study notes: reply shape is table-oriented and entirely driven by `udp_tunnel_nic_info`. The static VXLAN case fabricates a one-entry table with type bitset `0`, so consumers need to interpret entry type, not only table types.

## `sources/bpf-next/net/ethtool/wol.c`
- Purpose: implements Wake-on-LAN GET/SET via ethtool netlink.
- Important symbols: `wol_prepare_data()`, `wol_fill_reply()`, `ethnl_set_wol()`, `ethnl_wol_request_ops`.
- Dependencies/integration: relies on `ethtool_ops->{get_wol,set_wol}`, bitset helpers for WoL modes, and `dev->ethtool->wol_enabled` bookkeeping.
- Risks/study notes: secure-on password is suppressed in notifications and shown only for non-notify GET requests when `WAKE_MAGICSECURE` is supported. SET first reads current state, then applies partial updates. Unsupported mode bits or password without `WAKE_MAGICSECURE` produce explicit extack errors.

## `sources/bpf-next/net/handshake/Makefile`
- Purpose: build manifest for the generic handshake subsystem and its optional KUnit test object.
- Important symbols/configuration: `obj-y += handshake.o`, `handshake-y := alert.o genl.o netlink.o request.o tlshd.o trace.o`, `obj-$(CONFIG_NET_HANDSHAKE_KUNIT_TEST) += handshake-test.o`.
- Dependencies/integration: declares a composite object `handshake.o` from core sources; test build is feature-gated by Kconfig.
- Risks/study notes: the split cleanly separates runtime code from unit tests; any symbol exported only for tests is expected to be conditioned elsewhere.

## `sources/bpf-next/net/handshake/alert.c`
- Purpose: helpers for sending and parsing TLS Alert records on kTLS sockets.
- Important symbols: `tls_alert_send()`, `tls_get_record_type()`, `tls_alert_recv()`.
- Dependencies/integration: uses `SOL_TLS` control messages, `TLS_SET_RECORD_TYPE` / `TLS_GET_RECORD_TYPE`, `sock_sendmsg()`, and tracepoints from `trace/events/handshake.h`.
- Risks/study notes: `tls_alert_recv()` assumes the caller has already ensured a 2-byte alert payload in the first kvec. `tls_alert_send()` treats any nonnegative `sock_sendmsg()` result as success, not verifying short sends.

## `sources/bpf-next/net/handshake/genl.c`
- Purpose: auto-generated generic-netlink family definition for handshake commands and multicast groups.
- Important symbols: per-command policies `handshake_accept_nl_policy[]`, `handshake_done_nl_policy[]`, `handshake_nl_ops[]`, multicast groups `HANDSHAKE_NLGRP_NONE` / `HANDSHAKE_NLGRP_TLSHD`, and `handshake_nl_family`.
- Dependencies/integration: generated from `Documentation/netlink/specs/handshake.yaml`; handlers are implemented in `netlink.c`.
- Risks/study notes: this is ABI glue, so command IDs, maxattr bounds, and admin-permission flags matter more than algorithmic logic. Manual edits are discouraged by the generator header.

## `sources/bpf-next/net/handshake/genl.h`
- Purpose: generated header exporting handshake netlink family declarations and handler prototypes.
- Important symbols: `handshake_nl_accept_doit()`, `handshake_nl_done_doit()`, `handshake_nl_family`, multicast-group enum.
- Dependencies/integration: included by handshake runtime code; tied to the same YAML-generated ABI as `genl.c`.
- Risks/study notes: minimal logic, but central for keeping hand-written code aligned with generated family metadata.

## `sources/bpf-next/net/handshake/handshake-test.c`
- Purpose: KUnit coverage for handshake request allocation, submission, lookup, cancel, and destroy behavior.
- Important symbols: parametrized `handshake_req_alloc_case()`, submit/cancel tests, `test_destroy_func()`, and `handshake_api_suite`.
- Dependencies/integration: exercises APIs exported from `request.c` / `netlink.c`, creates real TCP sockets with `__sock_create()`, and uses `handshake_pernet()` to manipulate per-net pending limits.
- Risks/study notes: tests validate several lifecycle edge cases, especially that submission failure destroys the request and that cancel behavior differs before accept, after accept, and after completion. Coverage is API-level; it does not simulate real userspace netlink agents.

## `sources/bpf-next/net/handshake/handshake.h`
- Purpose: internal interface for the handshake subsystem.
- Important symbols: `struct handshake_net`, `struct handshake_req`, `struct handshake_proto`, flag enums, and prototypes for request/hash/netlink helpers.
- Dependencies/integration: shared across all handshake source files; models per-net pending state, per-request socket ownership, and protocol-specific callbacks.
- Risks/study notes: `hr_priv[]` is flexible-array private storage sized by `hp_privsize`, so protocol code must respect allocation sizing from `handshake_req_alloc()`.

## `sources/bpf-next/net/handshake/netlink.c`
- Purpose: runtime generic-netlink handling, per-net namespace setup, notification multicast, and module init/exit for the handshake service.
- Important symbols: `handshake_genl_notify()`, `handshake_genl_put()`, `handshake_nl_accept_doit()`, `handshake_nl_done_doit()`, `handshake_pernet()`, `handshake_init()/exit()`.
- Dependencies/integration: depends on the generated family in `genl.c`, request lifecycle helpers from `request.c`, per-net registration, and tracepoints.
- Risks/study notes: `handshake_nl_accept_doit()` converts a pending request into a published userspace fd and forces completion with `-EIO` on handoff failure. `handshake_net_exit()` attempts to drain pending requests, but the visible code splices `requests` into `hn->hn_requests`, which looks directionally suspicious and is worth checking against intended `list_splice_init()` usage.

## `sources/bpf-next/net/handshake/request.c`
- Purpose: owns handshake request allocation, socket-to-request hashing, submission, completion, cancelation, and destruction.
- Important symbols: global `handshake_rhashtbl`, `handshake_req_alloc()`, `handshake_req_submit()`, `handshake_complete()`, `handshake_req_cancel()`, `handshake_sk_destruct()`.
- Dependencies/integration: uses `rhashtable`, per-net state from `handshake_pernet()`, netlink notifications via `handshake_genl_notify()`, and socket destructor interposition to clean up outstanding requests when sockets die.
- Risks/study notes: request lifetime is delicate. Submit replaces `sk_destruct`, inserts into the hash, enqueues pending work, then notifies userspace. Completion and cancel both use `HANDSHAKE_F_REQ_COMPLETED` to resolve races. Destroy removes the request from the hash table and frees it, with optional protocol `hp_destroy()` callback first.

## `sources/bpf-next/net/handshake/tlshd.c`
- Purpose: TLS-specific handshake protocol adapter that packages kernel TLS handshake requests for a userspace `tlshd` handler and translates completion back to kernel consumers.
- Important symbols: `struct tls_handshake_req`, `tls_handshake_accept()`, `tls_handshake_done()`, `tls_handshake_proto`, exported entry points like `tls_client_hello_*()`, `tls_server_hello_*()`, `tls_handshake_cancel()`, `tls_handshake_close()`.
- Dependencies/integration: built on the generic handshake core plus kTLS, keyring APIs, and `uapi/linux/handshake.h` attribute IDs.
- Risks/study notes: completion passes `-status` to the consumer callback, so the netlink-reported status is interpreted as a positive errno-style code. PSK helpers populate peer identity arrays with explicit bounds. Session-close alert is only sent if `HANDSHAKE_F_REQ_SESSION` was set by successful completion.

## `sources/bpf-next/net/handshake/trace.c`
- Purpose: tracepoint instantiation unit for handshake events.
- Important symbols: `CREATE_TRACE_POINTS` and inclusion of `<trace/events/handshake.h>`.
- Dependencies/integration: provides the actual tracepoint definitions referenced from the other handshake sources.
- Risks/study notes: no runtime logic; ABI/signature drift would come from the trace header, not this file.

## `sources/bpf-next/net/hsr/Kconfig`
- Purpose: configuration surface for HSR/PRP support and its PRP duplicate-discard KUnit test.
- Important symbols/configuration: `CONFIG_HSR`, `CONFIG_PRP_DUP_DISCARD_KUNIT_TEST`.
- Dependencies/integration: HSR depends on kernel networking support generally; KUnit test depends on `KUNIT` and defaults under `KUNIT_ALL_TESTS`.
- Risks/study notes: help text explicitly warns that this is best-effort standard compliance and not validated for safety-critical deployment.

## `sources/bpf-next/net/hsr/Makefile`
- Purpose: build manifest for HSR/PRP runtime and optional KUnit tests.
- Important symbols/configuration: `obj-$(CONFIG_HSR) += hsr.o`, `hsr-y := ...`, `hsr-$(CONFIG_DEBUG_FS) += hsr_debugfs.o`, `obj-$(CONFIG_PRP_DUP_DISCARD_KUNIT_TEST) += prp_dup_discard_test.o`.
- Dependencies/integration: debugfs support is compiled conditionally; the core object links device, frame, netlink, slave, and forwarding logic.
- Risks/study notes: object layout reflects the subsystem split between topology/device management and duplicate-discard/forwarding logic.

## `sources/bpf-next/net/hsr/hsr_debugfs.c`
- Purpose: debugfs exposure for HSR/PRP node tables.
- Important symbols: `hsr_node_table_show()`, `hsr_debugfs_init()`, `hsr_debugfs_term()`, root helpers, and `hsr_debugfs_rename()`.
- Dependencies/integration: reads `struct hsr_priv` and node database under RCU; creates per-device `node_table` files beneath a global `hsr` debugfs root.
- Risks/study notes: purely diagnostic. Output differs for PRP vs HSR. Debugfs creation failures are logged but otherwise nonfatal, so runtime behavior should not depend on this path.

## `sources/bpf-next/net/hsr/hsr_device.c`
- Purpose: netdevice implementation for virtual HSR/PRP masters, including setup, MTU/features, timers, supervision-frame generation, VLAN propagation, and final topology assembly.
- Important symbols: `hsr_dev_setup()`, `hsr_dev_finalize()`, `hsr_dev_xmit()`, `hsr_check_carrier_and_operstate()`, supervision senders `send_hsr_supervision_frame()` / `send_prp_supervision_frame()`, and `hsr_device_ops`.
- Dependencies/integration: uses port management helpers, forwarding logic, frame-registry helpers, timers for announce/prune, debugfs setup, and protocol-operation tables `hsr_ops` / `prp_ops`.
- Risks/study notes: finalize order matters: create self node, register master, then attach slaves/interlink, then arm timers. PRP version mutates slave B MAC to slave A’s MAC. MTU is constrained by the smallest slave minus tag size. RedBox mode adds interlink handling and proxy announce/prune timers.

## `sources/bpf-next/net/hsr/hsr_device.h`
- Purpose: internal declarations for HSR device-management entry points.
- Important symbols: `hsr_dev_setup()`, `hsr_dev_finalize()`, `hsr_del_ports()`, `hsr_check_carrier_and_operstate()`, `hsr_get_max_mtu()`.
- Dependencies/integration: included by `hsr_main.c` and other HSR implementation files.
- Risks/study notes: thin interface layer; behavior is defined in `hsr_device.c`.

## `sources/bpf-next/net/hsr/hsr_forward.c`
- Purpose: core frame classification, tagging/stripping, forwarding, local delivery, and PRP/HSR drop policy implementation.
- Important symbols: `is_supervision_frame()`, `hsr_get_untagged_frame()`, `hsr_create_tagged_frame()`, `prp_create_tagged_frame()`, `hsr_drop_frame()`, `hsr_forward_skb()`, `fill_frame_info()`.
- Dependencies/integration: uses protocol ops from `hsr_priv->proto_ops`, node lookup and duplicate registration from `hsr_framereg.c`, and netdevice transmit/delivery paths.
- Risks/study notes: forwarding rules are topology-sensitive and contain special RedBox cases. Frame state is carried in `struct hsr_frame_info`, which may reference one of three skb forms (`std`, `hsr`, `prp`) and creates clones/copies lazily. Duplicate suppression is delegated to `register_frame_out()` via protocol ops.

## `sources/bpf-next/net/hsr/hsr_forward.h`
- Purpose: internal interface for forwarding/tagging helpers.
- Important symbols: prototypes for `hsr_forward_skb()`, tag conversion helpers, drop checks, and frame-info fillers.
- Dependencies/integration: consumed by device and main logic; coupled to `struct hsr_frame_info` from `hsr_framereg.h`.
- Risks/study notes: no logic here; interface shape shows the protocol split between HSR and PRP implementations.

## `sources/bpf-next/net/hsr/hsr_framereg.c`
- Purpose: maintains node databases, self/proxy node handling, duplicate-discard sequence tracking, supervision-frame node merging, and prune timers.
- Important symbols: `hsr_get_node()`, `hsr_get_seq_block()`, `hsr_handle_sup_frame()`, `hsr_register_frame_in()`, `hsr_register_frame_out()`, `prp_register_frame_out()`, `hsr_prune_nodes()`, `hsr_prune_proxy_nodes()`, `hsr_get_node_data()`.
- Dependencies/integration: central to forwarding; uses xarrays for sparse sequence-number blocks, RCU lists for node DBs, and netlink notifications `hsr_nl_ringerror()` / `hsr_nl_nodedown()`.
- Risks/study notes: duplicate discard is intentionally biased toward false negatives rather than false positives. Sequence tracking is per-node and per-port-count, with block reuse in a fixed ring buffer. Supervision-frame merge logic can collapse node B identity into node A and merge sequence history, which is subtle and concurrency-sensitive.

## `sources/bpf-next/net/hsr/hsr_framereg.h`
- Purpose: shared data structures and helpers for frame registration and duplicate detection.
- Important symbols: `struct hsr_frame_info`, `struct hsr_seq_block`, `struct hsr_node`, sequence-block macros, and exported APIs for node lookup/pruning/registration.
- Dependencies/integration: used across forwarding, device, and netlink-facing HSR code.
- Risks/study notes: `struct hsr_seq_block` uses a pseudo-flexible 2D bitmap layout sized by `hsr_seq_block_size(node)`, so callers must respect `seq_port_cnt`. Constants such as `HSR_SEQ_BLOCK_SHIFT` and `HSR_MAX_SEQ_BLOCKS` define duplicate-discard memory/performance behavior.

## `sources/bpf-next/net/hsr/hsr_main.c`
- Purpose: module entry/exit and netdevice notifier handling for HSR/PRP masters and slaves.
- Important symbols: `hsr_netdev_notify()`, `hsr_port_get_hsr()`, `hsr_get_version()`, module init/exit, and notifier block `hsr_nb`.
- Dependencies/integration: reacts to link/admin/address/MTU/unregister events, delegates to device/debugfs/netlink/frame-registry helpers, and exports `hsr_get_version()`.
- Risks/study notes: notifier path is where slave address changes propagate to the master and, for PRP, to slave B. Slave unregister can trigger automatic master teardown when no slaves remain. The module exit path calls `hsr_debugfs_remove_root()` even though root creation is not visible in this subset, so root lifecycle should be checked elsewhere.
